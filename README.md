<!DOCTYPE html>
<html lang="fr"><head>
    <script>
      (function() {
        // Capture host references before any artifact code runs: Window.parent
        // is [Replaceable] (a top-level `var parent` in artifact code would
        // replace the accessor with a data property), and a top-level
        // `const crypto` would shadow the global — either would otherwise
        // silently break the bridge for artifacts that worked before.
        const realParent = window.parent;
        const downloadTarget = '/';
        const cryptoObj = window.crypto;
        const RealURL = URL;
        const realDecodeURIComponent = decodeURIComponent;
        const RealTextEncoder = TextEncoder;
        const realAtob = atob;
        const realHistory = window.history;
        const RealHashChangeEvent = window.HashChangeEvent;
        const realDispatchEvent = window.dispatchEvent.bind(window);
        // html-to-image is only used by takeScreenshot: fetched on first use, not as a
        // parser-blocking tag. Native fetch, captured before the proxy override below.
        const realFetch = typeof window.fetch === 'function' ? window.fetch.bind(window) : null;
        const HTML_TO_IMAGE_SRC = "https://cdnjs.cloudflare.com/ajax/libs/html-to-image/1.11.13/html-to-image.min.js";
        const HTML_TO_IMAGE_INTEGRITY = "sha512-iZ2ORl595Wx6miw+GuadDet4WQbdSWS3JLMoNfY8cRGoEFy6oT3G9IbcrBeL6AfkgpA51ETt/faX6yLV+/gFJg==";
        let htmlToImageLoad = null;
        const loadHtmlToImage = () => {
          if (!htmlToImageLoad) {
            htmlToImageLoad = (realFetch
              ? realFetch(HTML_TO_IMAGE_SRC, { integrity: HTML_TO_IMAGE_INTEGRITY, credentials: 'omit', referrerPolicy: 'no-referrer' })
              : Promise.reject(new Error('fetch unavailable'))
            )
              .then((res) => {
                if (!res.ok) throw new Error('html-to-image failed to load (' + res.status + ')');
                return res.text();
              })
              .then((source) => {
                // UMD bundle: hide the artifact's AMD/CommonJS globals so it takes the
                // window-global branch; inline script text runs synchronously on insert.
                const hidden = ['define', 'module', 'exports'].map((k) => {
                  const entry = { k, own: Object.prototype.hasOwnProperty.call(window, k), v: window[k] };
                  try { window[k] = undefined; } catch (e) {}
                  return entry;
                });
                try {
                  const el = document.createElement('script');
                  el.text = source;
                  (document.head || document.documentElement).appendChild(el);
                } finally {
                  hidden.forEach(({ k, own, v }) => {
                    try { if (own) { window[k] = v; } else { delete window[k]; } } catch (e) {}
                  });
                }
                if (!window.htmlToImage) throw new Error('html-to-image unavailable after load');
                return window.htmlToImage;
              });
            // A failed load may be transient; let the next screenshot retry.
            htmlToImageLoad.catch(() => { htmlToImageLoad = null; });
          }
          return htmlToImageLoad;
        };
        // crypto.randomUUID exists only in Secure Contexts; fall back to a
        // unique non-crypto id elsewhere (http://LAN-IP dev flows) —
        // uniqueness is what the bridge needs, unpredictability is
        // defense-in-depth on top of the source guards.
        const newRequestId =
          cryptoObj && typeof cryptoObj.randomUUID === "function"
            ? function () { return cryptoObj.randomUUID(); }
            : function () { return Date.now() + "-" + Math.random(); };

        // Bridge request ids are crypto-random (not sequential) so they
        // cannot be predicted by other frames in the tab.
        let callbacksMap = new Map();
        let streamControllers = new Map();
        
        window.claude = {
          complete: (prompt) => {
            return new Promise((resolve, reject) => {
              const id = newRequestId();
              callbacksMap.set(id, { resolve, reject });
              realParent.postMessage({ type: 'claudeComplete', id, prompt }, '*');
            });
          }
        };

        // storage.get and .list calls not yet answered, read by the parent at this frame's 'load' (an answer may restyle the page); counted
        // here, not there, because WebKit can run this frame's 'load' in the parent before a message posted while parsing has arrived.
        let storageReadsOut = 0;
        try { Object.defineProperty(window, '__storageReadsOut', { configurable: true, get: () => storageReadsOut }); } catch (e) {}
        window.storage = {
          get: (key, shared = false) => {
            return new Promise((resolve, reject) => {
              const id = newRequestId();
              callbacksMap.set(id, { resolve, reject });
              realParent.postMessage({ type: 'storageGet', id, key, shared }, '*');
              storageReadsOut += 1;
            });
          },
          set: (key, value, shared = false) => {
            return new Promise((resolve, reject) => {
              const id = newRequestId();
              callbacksMap.set(id, { resolve, reject });
              realParent.postMessage({ type: 'storageSet', id, key, value, shared }, '*');
            });
          },
          delete: (key, shared = false) => {
            return new Promise((resolve, reject) => {
              const id = newRequestId();
              callbacksMap.set(id, { resolve, reject });
              realParent.postMessage({ type: 'storageDelete', id, key, shared }, '*');
            });
          },
          list: (prefix, shared = false) => {
            return new Promise((resolve, reject) => {
              const id = newRequestId();
              callbacksMap.set(id, { resolve, reject });
              realParent.postMessage({ type: 'storageList', id, prefix, shared }, '*');
              storageReadsOut += 1;
            });
          }
        };

        // Same as installObjectUrlProxy in @ant/chat's sandboxObjectUrlProxy.ts, which gives the reasons; change both together.
        const blobsByUrl = new Map();
        const realCreateObjectURL = URL.createObjectURL;
        const realRevokeObjectURL = URL.revokeObjectURL;
        const hasNoOrigin = window.origin === "null";
        URL.createObjectURL = (blob) => {
          const type = String(blob?.type);
          const url = !hasNoOrigin && /^image[/](png|jpe?g|gif|webp|avif|bmp|hei[cf])$/.test(type)
            ? realCreateObjectURL(blob.slice(0, blob.size, type))
            : `blob-request://blob-${Date.now()}-${Math.random()}`;
          blobsByUrl.set(url, blob);
          return url;
        };
        URL.revokeObjectURL = (url) => {
          setTimeout(() => blobsByUrl.delete(url));
          realRevokeObjectURL(url);
        };

        // Override global fetch with streaming support
        window.fetch = (url, init = {}) => {
          return new Promise((resolve, reject) => {
            const id = newRequestId();
            const channelId = `fetch-${id}-${Date.now()}`;
            
            callbacksMap.set(id, { 
              resolve: (response) => {
                // Null-body statuses: Response(stream, {status: 204}) throws
                // per the Fetch spec, which would escape this resolver and
                // hang the artifact's await forever.
                if (response.status === 204 || response.status === 205 || response.status === 304) {
                  try {
                    resolve(new Response(null, {
                      status: response.status,
                      statusText: response.statusText,
                      headers: response.headers
                    }));
                  } catch (err) {
                    // Invalid statusText/header bytes can throw here too.
                    reject(new TypeError(
                      'Bridge fetch: unconstructable response (status ' + response.status + ')'
                    ));
                  }
                  return;
                }
                // Create a ReadableStream for the response body
                const stream = new ReadableStream({
                  start(controller) {
                    streamControllers.set(channelId, controller);
                  },
                  cancel() {
                    streamControllers.delete(channelId);
                  }
                });
                
                // Create and return the Response with the stream. Response()
                // requires status in [200, 599]; an opaque/no-cors fetch
                // forwards status 0, which would throw here and escape the
                // resolver, hanging the artifact's await. Surface it as a
                // network-error-shaped rejection instead.
                try {
                  resolve(new Response(stream, {
                    status: response.status,
                    statusText: response.statusText,
                    headers: response.headers
                  }));
                } catch (err) {
                  streamControllers.delete(channelId);
                  reject(new TypeError(
                    'Bridge fetch: unconstructable response (status ' + response.status + ')'
                  ));
                }
              },
              reject,
              channelId
            });
            
            realParent.postMessage({
              type: 'proxyFetch',
              id,
              url,
              init,
              channelId
            }, '*');
          });
        };

        window.addEventListener('message', async (event) => {
          // Only the embedding parent may drive the bridge — sibling and
          // nested frames can also postMessage into this window.
          if (event.source !== realParent) return;
          if (event.data.type === 'takeScreenshot') {
            // Echo the request's nonce so the requester can correlate the
            // reply to ITS request — a reply without the expected nonce
            // (e.g. from a stale pre-remount artifact) is ignored upstream.
            const screenshotNonce = event.data.nonce;
            const rootElement = document.getElementById('artifacts-component-root-html');
            if (!rootElement) {
              realParent.postMessage({
                type: 'screenshotError',
                nonce: screenshotNonce,
                error: new Error('Root element not found'),
              }, '*');
              return;
            }
            // Catch CDN load failures and toPng errors so the parent always
            // gets a response instead of hanging forever.
            try {
              const htmlToImage = await loadHtmlToImage();
              // Draws only the top, 630/1200 of the width tall, as the link preview is 1200x630. `height` also shortens html-to-image's copy of the root and
              // what its % min- and max-height resolve against, which moves centred content; `style` undoes that. Keep in step with app/page.tsx.
              const previewHeight = Math.ceil((rootElement.offsetWidth * 630) / 1200);
              const screenshot = await htmlToImage.toPng(rootElement, {
                ...(rootElement.offsetHeight > previewHeight && {
                  height: previewHeight,
                  style: { height: window.getComputedStyle(rootElement).height, minHeight: '0', maxHeight: 'none' },
                }),
                imagePlaceholder:
                  "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAAAXNSR0IArs4c6QAAAA1JREFUGFdjePDgwX8ACOQDoNsk0PMAAAAASUVORK5CYII=",
              });
              realParent.postMessage({
                type: 'screenshotData',
                nonce: screenshotNonce,
                data: screenshot,
              }, '*');
            } catch (err) {
              realParent.postMessage({
                type: 'screenshotError',
                nonce: screenshotNonce,
                error: err instanceof Error ? err : new Error(String(err)),
              }, '*');
            }
          } else if (event.data.type === 'claudeComplete') {
            const callback = callbacksMap.get(event.data.id);
            if (!callback) return;
            if (event.data.error) {
              callback.reject(new Error(event.data.error));
            } else {
              callback.resolve(event.data.completion);
            }
            callbacksMap.delete(event.data.id);
          } else if (event.data.type === 'proxyFetchResponse') {
            const callback = callbacksMap.get(event.data.id);
            if (!callback) return;
            if (event.data.error) {
              callback.reject(new Error(event.data.error));
              callbacksMap.delete(event.data.id);
            } else {
              // Initial response with headers, status, etc.
              callback.resolve({
                status: event.data.status,
                statusText: event.data.statusText,
                headers: event.data.headers
              });
              // Don't delete the callback yet if streaming
              if (!event.data.body) {
                callbacksMap.delete(event.data.id);
              }
            }
          } else if (event.data.type === 'proxyFetchStream') {
            // Handle streaming data chunks
            const controller = streamControllers.get(event.data.channelId);
            if (controller) {
              if (event.data.error) {
                controller.error(new Error(event.data.error));
                streamControllers.delete(event.data.channelId);
              } else if (event.data.done) {
                controller.close();
                streamControllers.delete(event.data.channelId);
                // Clean up the callback
                const callback = Array.from(callbacksMap.entries()).find(
                  ([_, value]) => value.channelId === event.data.channelId
                );
                if (callback) {
                  callbacksMap.delete(callback[0]);
                }
              } else if (event.data.chunk) {
                controller.enqueue(new Uint8Array(event.data.chunk));
              }
            }
          } else if (event.data.type === 'storageGet') {
            const callback = callbacksMap.get(event.data.id);
            if (!callback) return;
            storageReadsOut -= 1;
            if (event.data.error) {
              callback.reject(Object.assign(new Error(event.data.error), { code: event.data.code }));
            } else {
              callback.resolve(event.data.result);
            }
            callbacksMap.delete(event.data.id);
          } else if (event.data.type === 'storageSet') {
            const callback = callbacksMap.get(event.data.id);
            if (!callback) return;
            if (event.data.error) {
              callback.reject(new Error(event.data.error));
            } else {
              callback.resolve(event.data.result);
            }
            callbacksMap.delete(event.data.id);
          } else if (event.data.type === 'storageDelete') {
            const callback = callbacksMap.get(event.data.id);
            if (!callback) return;
            if (event.data.error) {
              callback.reject(new Error(event.data.error));
            } else {
              callback.resolve(event.data.result);
            }
            callbacksMap.delete(event.data.id);
          } else if (event.data.type === 'storageList') {
            const callback = callbacksMap.get(event.data.id);
            if (!callback) return;
            storageReadsOut -= 1;
            if (event.data.error) {
              callback.reject(new Error(event.data.error));
            } else {
              callback.resolve(event.data.result);
            }
            callbacksMap.delete(event.data.id);
          }
        });

        // An SVG <a> exposes href as an SVGAnimatedString; its baseVal is the attribute
        // as written, so resolve it against the base URL as the browser does for an HTML <a>.
        const resolvedHref = (linkEl) => {
          if (typeof linkEl.href === "string") return linkEl.href;
          const written = linkEl.href?.baseVal;
          // A same-document SVG link, such as one that begins an animation, stays with the browser.
          if (!written || written.trim().startsWith("#")) return "";
          try {
            return new RealURL(written, linkEl.baseURI).href;
          } catch (error) {
            return written;
          }
        };

        // This frame's URL is about:srcdoc, so the browser resolves "#id" against the renderer
        // page and would load that page in the frame instead of scrolling.
        const sameDocumentFragment = (linkEl) => {
          const written = linkEl.getAttribute("href")?.trim();
          if (!written?.startsWith("#") || document.querySelector("base[href]")) return null;
          return written.slice(1);
        };

        // Same as focusFragmentTarget in app/page.tsx; change both together.
        const focusFragmentTarget = (target, focusVisible) => {
          if (!document.hasFocus() || target === document.body) return;
          target.focus({ preventScroll: true, focusVisible });
          if (document.activeElement === target || target.hasAttribute("tabindex")) return;
          const takeBack = () => {
            if (document.activeElement === target) return;
            target.removeAttribute("tabindex");
            target.removeEventListener("blur", takeBack);
          };
          target.setAttribute("tabindex", "-1");
          target.addEventListener("blur", takeBack);
          target.focus({ preventScroll: true, focusVisible });
          takeBack();
        };

        // Not location.replace: a navigation also scrolls and moves focus. replaceState fires no hashchange, so the page is told here.
        const moveAddress = (fragment) => {
          const oldURL = window.location.href;
          const newURL = new RealURL("#" + fragment, oldURL).href;
          if (newURL === oldURL) return;
          try {
            realHistory.replaceState(realHistory.state, "", newURL);
          } catch (error) {
            // Safari and Firefox throw when it is called too often.
            return;
          }
          setTimeout(() => realDispatchEvent(new RealHashChangeEvent("hashchange", { oldURL, newURL })));
        };

        const scrollToFragment = (fragment, linkEl) => {
          let decoded = fragment;
          try {
            decoded = realDecodeURIComponent(fragment);
          } catch (error) {}
          let target = document.getElementById(fragment) ?? document.getElementById(decoded);
          for (const named of target ? [] : document.getElementsByName(decoded)) {
            if (named.localName === "a") {
              target = named;
              break;
            }
          }
          if (target) {
            target.scrollIntoView();
            focusFragmentTarget(target, linkEl.matches(":focus-visible"));
          } else if (decoded.toLowerCase() === "top") {
            window.scrollTo(0, 0);
          } else {
            return false;
          }
          return true;
        };

        // Same decoder as dataUrlFile in app/page.tsx; change both together.
        const hexPair = /^[0-9a-f]{2}$/i;
        const dataUrlFile = (href) => {
          const hash = href.indexOf("#");
          const url = hash === -1 ? href : href.slice(0, hash);
          const comma = url.indexOf(",");
          if (comma === -1) return null;
          const header = url.slice(0, comma);
          const payload = url.slice(comma + 1);
          const mimeMatch = header.match(/data:([^;]+)/);
          const mimeType = mimeMatch ? mimeMatch[1] : "application/octet-stream";
          const declaredBase64 = header
            .split(";")
            .slice(1)
            .some((param) => param.trim().toLowerCase() === "base64");
          const type = mimeMatch ? mimeMatch[1].trim().toLowerCase() : "";
          const binaryType = type !== "" && !type.startsWith("text/");
          if (declaredBase64 || (binaryType && !payload.includes("%"))) {
            let binary = null;
            try {
              binary = realAtob(
                payload.replace(/%([0-9a-f]{2})/gi, (_, hex) => String.fromCharCode(parseInt(hex, 16))),
              );
            } catch (error) {
              if (declaredBase64) return null;
            }
            if (binary !== null) {
              const bytes = new Uint8Array(binary.length);
              for (let i = 0; i < binary.length; i++) {
                bytes[i] = binary.charCodeAt(i);
              }
              return { mimeType, data: bytes.buffer };
            }
          }
          const input = new RealTextEncoder().encode(payload);
          const bytes = new Uint8Array(input.length);
          let length = 0;
          for (let i = 0; i < input.length; i++) {
            if (input[i] === 0x25 && i + 2 < input.length) {
              const pair = String.fromCharCode(input[i + 1], input[i + 2]);
              if (hexPair.test(pair)) {
                bytes[length++] = parseInt(pair, 16);
                i += 2;
                continue;
              }
            }
            bytes[length++] = input[i];
          }
          return { mimeType, data: bytes.slice(0, length).buffer };
        };

        const onLinkClick = (event) => {
          // Not instanceof Element: an artifact's own top-level class Element shadows the global.
          if (typeof event.target?.closest !== "function") return;
    
          const linkEl = event.target.closest("a, area[href]");
          const href = linkEl && resolvedHref(linkEl);
          if (!href) return;

          const fragment = sameDocumentFragment(linkEl);
          if (fragment !== null) {
            const handledByArtifact = event.defaultPrevented;
            event.preventDefault();
            if (handledByArtifact || fragment === "") return;
            // Not for a script's click while the person is in the chat: the page may take the keyboard when its address changes.
            if (true && (event.isTrusted || document.hasFocus())) moveAddress(fragment);
            if (scrollToFragment(fragment, linkEl)) return;
            // A fragment that names nothing in the artifact may name something in the host,
            // such as a project thread. The artifact's own listeners still see the click.
            realParent.postMessage({ type: 'openExternal', href }, '*');
            return;
          }
          const filename = linkEl.getAttribute("download") ?? "";
    
          event.preventDefault();
          event.stopImmediatePropagation();
          followLink(href, filename);
        };

        const followLink = (href, filename) => {
          if (/^blob(-request)?:/.test(href)) {
            const blob = blobsByUrl.get(href);
            if (!blob) return;
            void blob.arrayBuffer().then((data) => {
              realParent.postMessage({
                type: "downloadFile",
                filename,
                data,
                mimeType: blob.type || "application/octet-stream",
              }, downloadTarget);
            });
          } else if (href.startsWith("data:")) {
            const file = dataUrlFile(href);
            if (!file) return;
            realParent.postMessage({
              type: "downloadFile",
              filename,
              data: file.data,
              mimeType: file.mimeType,
            }, downloadTarget);
          } else {
            let linkUrl;
            try {
              linkUrl = new URL(href);
            } catch (error) {
              return;
            }
    
            if (linkUrl.hostname === window.location.hostname) return;
      
            realParent.postMessage({
              type: 'openExternal',
              href,
            }, '*');
          }
        };
        window.addEventListener('click', onLinkClick);

        // HACK: a click on an <a download> or blob: link that is not in the document, or a dispatched click that does not bubble, never reaches the window
        // listener, so the link gets a listener of its own while its click() or dispatchEvent() runs, after the artifact's. Change with app/page.tsx.
        const RealAnchor = window.HTMLAnchorElement;
        const RealMouseEvent = window.MouseEvent;
        const anchorProto = RealAnchor?.prototype;
        const superProto = anchorProto && Object.getPrototypeOf(anchorProto);
        if (typeof RealAnchor === 'function' && typeof RealMouseEvent === 'function' && typeof superProto?.click === 'function' && typeof superProto?.dispatchEvent === 'function') {
          const onMissedClick = (event) => {
            if (!event.defaultPrevented) onLinkClick(event);
          };
          // A click that the artifact stops on its way up, or one in a shadow root, is missed too, and the browser drops that download without a word.
          // An input, label or summary inside the link takes the click. The wait lets the artifact cancel it first.
          window.addEventListener('click', (event) => {
            const pressed = event.composedPath().find((el) => ['a', 'input', 'label', 'summary'].includes(el.localName));
            if (pressed instanceof RealAnchor && !pressed.isContentEditable && event instanceof RealMouseEvent && event.cancelable) setTimeout(() => {
              if (!event.defaultPrevented && pressed.matches('[download][href^="blob:"]')) followLink(pressed.href, pressed.download);
            });
          }, true);
          // Links whose click() or dispatchEvent() is running, so a call made during it leaves the outer call's listener in place.
          const listening = new WeakSet();
          const callHearingMissed = (anchor, bubbles, call) => {
            if (!(anchor instanceof RealAnchor) || !anchor.matches('[download], [href^="blob:"]') || (anchor.isConnected && bubbles) || listening.has(anchor)) {
              return call();
            }
            listening.add(anchor);
            anchor.addEventListener('click', onMissedClick);
            try {
              return call();
            } finally {
              listening.delete(anchor);
              anchor.removeEventListener('click', onMissedClick);
            }
          };
          anchorProto.click = function () {
            return callHearingMissed(this, true, () => superProto.click.call(this));
          };
          anchorProto.dispatchEvent = function (event) {
            const call = () => superProto.dispatchEvent.call(this, event);
            return event instanceof RealMouseEvent && event.type === 'click' ? callHearingMissed(this, event.bubbles, call) : call();
          };
        }

        const originalOpen = window.open;
        window.open = function (url) {
          realParent.postMessage({
            type: "openExternal",
            href: url,
          }, "*");
        };

        window.addEventListener('error', (event) => {
          realParent.postMessage({ type: 'console', message: 'Uncaught Error: ' + event.message }, '*');
        });
        const { failedLoadText, forwardConsole } = (() => {
          function failedLoadText(r){try{const t=r;if(t.isTrusted!==!0||t.type!=="error")return;const e=t.target,i=e.complete===!1||e.naturalWidth>0||e.error===null;if(e.nodeType!==1||i)return;const n=e.currentSrc!==e.src&&e.currentSrc||e.getAttribute("src")||e.getAttribute("href");return n?`Couldn\u2019t load ${n.length>200?n.slice(0,100)+"\u2026"+n.slice(-100):n}`:void 0}catch{return}}function forwardConsole(r,t){const e=String,i=o=>{try{return failedLoadText(o)??e(o??"")}catch{return"[object Object]"}},n=[["log",""],["error","Error: "],["warn","Warning: "]];for(const[o,s]of n){const u=r[o];r[o]=(...c)=>{u.apply(r,c),t(s+c.map(i).join(" "))}}}
          return { failedLoadText, forwardConsole };
        })();
        // Only for a page that still shows nothing a second later: one that draws usually works on after a refused sound or a failed side call.
        // A frame hidden behind the code view has no height, so a full-window canvas there would read as empty.
        window.addEventListener('unhandledrejection', (event) => {
          // Read now: within the second, the page can point the same element at another file.
          const failedLoad = failedLoadText(event.reason);
          setTimeout(() => {
            if (event.defaultPrevented || document.readyState === 'loading' || !window.innerHeight) return;
            for (const el of document.querySelectorAll('body *')) {
              if (el.getBoundingClientRect().height > 0) return;
            }
            if (document.body?.innerText.trim()) return;
            realParent.postMessage({ type: 'console', message: 'Uncaught Error: ' + (event.reason?.message || failedLoad || event.reason) }, '*');
          }, 1000);
        });

        try {
          (() => {
            const u=URL;function guardAgainstLeaving(t,d,g){const{navigation:n}=t;if(t===t.top||!(n instanceof t.EventTarget&&"currentEntry"in n))return()=>{};const{document:o,navigator:s}=t,i="userAgentData"in s,v=i?/^about:/:/^(?!https?:|data:|blob:)/,c=a=>{const{canIntercept:f,destination:l,downloadRequest:h}=a;if(a.defaultPrevented||!a.cancelable||f||h!==null||v.test(l.url)||(a.preventDefault(),!o.hasFocus()||!i&&o.activeElement?.matches(":read-write")))return;const e=new u(l.url),r=new u(o.baseURI);e.protocol==="blob:"||e.origin!==r.origin?s.userActivation?.isActive!==!1&&d(e.href):i&&e.hash&&e.pathname+e.search===r.pathname+r.search&&g?.(e.hash.slice(1))};return n.addEventListener("navigate",c),()=>n.removeEventListener("navigate",c)}
            guardAgainstLeaving(window, (href) => followLink(href, ""), (fragment) => {
              if (true) moveAddress(fragment);
              scrollToFragment(fragment, document.activeElement ?? document.documentElement);
            });
          })();
        } catch (e) {}

        try {
          if (false) (() => {
            const U=/^(text|search|url|tel|email|password|number|date|month|week|time|datetime-local)$/;function sendSubmitEvents(o){const{document:d,SubmitEvent:w}=o,{apply:x,get:m,getPrototypeOf:A}=Reflect,{stringify:K}=JSON,{max:D}=Math,I=String,r=o.HTMLFormElement.prototype,C=o.Document.prototype,L=m(r,"requestSubmit");let M=!L;const u=d.createElement("form");if(u.addEventListener("submit",t=>{M=!0,t.preventDefault(),t.stopPropagation()}),d.documentElement.append(u),u.requestSubmit?.(),u.remove(),M)return;const v=o.setTimeout.bind(o),R=o.clearTimeout.bind(o),c=(t,e)=>m(r,e,t),p=new WeakSet,k=t=>/^(submit|image)$/.test(t.type),E=(t,e)=>{if(p.has(t)||!c(t,"isConnected"))return;const n=C.hasFocus.call(d)?"reportValidity":"checkValidity";p.add(t);const s=(c(t,"noValidate")||e?.formNoValidate||r[n].call(t))&&r.dispatchEvent.call(t,new w("submit",{bubbles:!0,cancelable:!0,submitter:e}));p.delete(t),s&&(e?.formMethod||c(t,"method"))==="dialog"&&r.closest.call(t,"dialog")?.close(e?.getAttribute("value")??void 0)},f=t=>t.composedPath().find(e=>e.tagName==="BUTTON"||e.tagName==="INPUT");let T=0,H=0;const S=t=>{T+=t.filter(({target:e,attributeName:n,oldValue:s})=>!n||r.getAttribute.call(e,n)!==s).length},b=new o.MutationObserver(S),g=t=>{S(b.takeRecords());const e=[...c(t,"elements")];return K([T,e.map(n=>[n.checked,I(n.value)])])},N=(t,e)=>{for(const n of[d,t.getRootNode()])b.observe(n,{subtree:!0,childList:!0,attributeOldValue:!0,characterData:!0});return R(H),H=v(()=>b.disconnect(),1e3),g(e)},h=()=>{T++};let y;const O=t=>{const e=f(t);y=t.type==="keydown"&&t.key==="Enter"&&e?.form?N(e,e.form):void 0},F=new WeakMap,V=t=>{const e=f(t);if(e?.form){const n=N(e,e.form);F.set(e,t.isTrusted&&!t.detail&&y||n)}},P=new WeakSet,B=o.EventTarget.prototype,_=Object.freeze({__proto__:null,apply(t,e,n){x(t,e,n),e&&n[0]==="click"&&P.add(e)}});B.addEventListener=new Proxy(m(B,"addEventListener"),_);const q=(t,e)=>{const n=t.composedPath(),s=D(n.indexOf(e.form),n.indexOf(e)+1),l=e.hasAttribute("type");return n.slice(0,s).some(i=>i.onclick||!l&&P.has(i))},W=Object.entries({click:V,copy:h,DOMActivate:t=>{const e=f(t);t.isTrusted&&e?.form&&k(e)&&!e.matches(":disabled")&&!q(t,e)&&g(e.form)===F.get(e)&&E(e.form,e)},keydown:O,keypress:t=>{const e=t.composedPath()[0],{form:n}=e,s=a=>a.tagName==="INPUT"&&U.test(a.type);if(!t.isTrusted||t.key!=="Enter"||!n||!s(e))return;const l=e.getRootNode(),i=[...c(n,"elements"),...A(l).querySelectorAll.call(l,"input[type=image]")].filter(a=>a.form===n);if(i.filter(s).length===1&&!i.some(k)){const a=y;v(()=>{!t.defaultPrevented&&g(n)===a&&E(n,null)})}},keyup:O,focusin:h,submit:h});for(const[t,e]of W)o.addEventListener(t,e,!0);r.requestSubmit=function(t){L.call(this,t),E(this,t??null)}}
            sendSubmitEvents(window);
          })();
        } catch (e) {}

        try {
          (() => {
            const m=1e3,b=Reflect.apply;function lacksWebgl(e,l=Object.getOwnPropertyDescriptor(e.HTMLCanvasElement.prototype,"getContext")?.value){if(typeof e.WebGLRenderingContext!="function")return!0;if(typeof l!="function")return!1;const u=e.document.createElement("canvas"),o=b(l,u,["webgl"])??b(l,u,["experimental-webgl"]);return o instanceof e.WebGLRenderingContext&&o.getExtension("WEBGL_lose_context")?.loseContext(),o===null}function watchWebgl(e,l){const u=e.setTimeout.bind(e),o=e.HTMLCanvasElement.prototype,i=Object.getOwnPropertyDescriptor(o,"getContext"),f=i?.value;if(!i||typeof f!="function")return()=>{};let s=!1,d=!1,p=!1,c=null;const g=new WeakSet,h=new WeakSet,C=t=>{const{width:n,height:r}=t.getBoundingClientRect();return t.isConnected&&t.ownerDocument===e.document&&n>0&&r>0},a=()=>{d||(d=p)},L=(t,n,r)=>{if(n!=="webgl"&&n!=="webgl2"&&n!=="experimental-webgl"){r&&h.add(t);return}if(r){c=!0;return}s||g.has(t)||(c??(c=!lacksWebgl(e,f)),!c&&(g.add(t),e.addEventListener("error",a),e.addEventListener("unhandledrejection",a),p=!0,u(()=>{p=!1},0),u(()=>{!s&&!h.has(t)&&(d||C(t))&&(s=!0,l())},1e3)))};return Object.defineProperty(o,"getContext",{...i,value:function(...n){const r=b(f,this,n);try{L(this,n[0],r!==null)}catch{}return r}}),()=>{s=!0,e.removeEventListener("error",a),e.removeEventListener("unhandledrejection",a),Object.defineProperty(o,"getContext",i)}}
            watchWebgl(window, () => realParent.postMessage({ type: 'webglUnavailable' }, '*'));
          })();
        } catch (e) {}

        try {
          (() => {
            const H=Reflect.apply,x=/^(pointer|mouse)(down|up)$|^touch(start|end)$|^click$/,R=500;function gateFocus(t,M){const o=t.document,a=o.hasFocus.bind(o),m=t.setTimeout.bind(t),g=t.queueMicrotask.bind(t),y=t.performance.now.bind(t.performance),L=t.Element;let l=null,i={},E=null,f=!1,d=!1,p=0;const r=(e,n)=>{const s=e,b=s[n];return s[n]=function(...v){const k=t.event;if(a()||y()<p||k?.isTrusted&&x.test(k.type)){H(b,this,v);return}E=o.activeElement,this instanceof L?(this===l||!f)&&(i={...this===l&&i,[n]:v},l=this,f=!0,g(()=>f=!1)):l??(l=o.body),d||(d=!0,M())},()=>{s[n]=b}},S=[r(t,"focus"),r(t.HTMLElement.prototype,"focus"),r(t.SVGElement.prototype,"focus"),r(t.HTMLInputElement.prototype,"select"),r(t.HTMLTextAreaElement.prototype,"select")];let u=null;const T=()=>{const e=u;if(u=null,!a())return;const n=l,s=i;l=null,i={},(o.activeElement===o.body||e===null&&o.activeElement===E)&&o.getSelection()?.isCollapsed!==!1&&(e===null||e==="mouse")&&(n?.localName==="iframe"&&n.blur(),n?.focus({...s.focus?.[0],...e!==null&&{preventScroll:!0}}),s.select&&n?.select())},h=new AbortController,c=(e,n,s=!1)=>t.addEventListener(e,n,{capture:s,signal:h.signal});c("pointerdown",e=>u=e.pointerType,!0),c("pointercancel",()=>u=null,!0),c("blur",()=>{u=null,p=0});for(const e of["pointerdown","contextmenu"])c(e,n=>{n.isTrusted&&(n.button>0||e==="contextmenu")&&(p=y()+R)},!0);return c("click",e=>{e.isTrusted&&u!==null&&!a()&&t.focus(),m(T,0)},!0),c("focus",()=>{d=!1,m(()=>u??T(),0)},!0),()=>{h.abort(),l=null,S.forEach(e=>e())}}
            gateFocus(window, () => realParent.postMessage({ type: 'focusRefused' }, '*'));
          })();
        } catch (e) {}

        // Last, so that if this throws, everything above is already set up.
        forwardConsole(window.console, (line) => realParent.postMessage({ type: 'console', message: line }, '*'));
      })();
    </script>
  <style id="claude-scrollbar">@layer claude-scrollbar{*{scrollbar-width:thin}html{scrollbar-color:rgb(128 128 128 / 50%) transparent}}</style><script>
(function(){"use strict";if(window.__coworkHtmlReviewGuest)return;window.__coworkHtmlReviewGuest=2;var READY_TYPE="__cowork_html_review_ready__";var SEL_CLASS="__cwhr-sel";var CONTEXT_LEN=32;var EXACT_CAP=1000;var port=null;var mode=false;var chordLive=false;var pins=[];var quotes=[];var quoteRanges=Object.create(null);var hoverEl=null;var selected=null;var hasTextSel=false;var rafPending=false;var _MessageChannel=window.MessageChannel;var _topPost=window.top.postMessage.bind(window.top);var _frame=window.frameElement;function scaled(px){return _frame&&_frame.offsetWidth?px*_frame.getBoundingClientRect().width/ _frame.offsetWidth:px;}function scaledBox(r){var k=scaled(1);return{x:r.left*k,y:r.top*k,w:r.width*k,h:r.height*k};}function visibleText(el){var t=typeof el.innerText==="string"?el.innerText:(el.textContent||"");return t.replace(/\s+/g," ").trim();}var BUBBLE_CURSOR= "url(\"data:image/svg+xml,%3Csvg%20xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg'%20width%3D'24'%20height%3D'24'%20viewBox%3D'0%200%2024%2024'%3E%3Cpath%20d%3D'M12%20.5h0A11.5%2011.5%200%200%201%2023.5%2012v0A11.5%2011.5%200%200%201%2012%2023.5H2.5a2%202%200%200%201-2-2V12A11.5%2011.5%200%200%201%2012%20.5Z'%20fill%3D'%23fff'%20stroke%3D'rgba(0%2C0%2C0%2C0.22)'%20stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E\") 1 23, url(\"data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAACjklEQVR4AbRWS2gaURR9TGpiFTUEWpKQkA+EruqizWcRSBRT/G8KKpXiyo0ra1fVNiDFLmypFUo3iht/iO4Uay1FGwtFECl1p6KWLly4CGqrSMTY+wRFQ7WhGYd7Zu697845b+7M8B6BJh+UxcXFG3a7XeTxeHQAC+C12+1+ZLPZhHgMbp8FjLWxAkaj8U48Hg8lEomfIpEoLBaLLTKZTAd4LJFI3kD8HsZ+xGKxoMFgYI9T+JvAtUAg8FylUn3hcDj8ra0t6vLyMmKxWIhCofSAfZyDMRqXy+Wr1eqvPp/vKYjMAEZsRMDpdN6MRCKf+Xz+8cbGBm2kckIAtXShUGgKh8Mnfr9/Ybh0IKDT6a4vLS19EggE+wwGY7jmUj6TyUTQyv35+fmP0MbBexkISKVS+97e3u1LsU0oAo67Go3G1i/pCZjN5t3Nzc0H/zPzPlH/ip8EWvbQYrHs4hwWmN3e3n62traGfZy7MtbX12fYbPYTIKIQOzs7C6urq/cgINVWVlaO4EtjEXq9nken06mksgMZtJthtVp5xNzcHBsEIEWu0Wg0RKVS2USz2WTigFx6hPCkMTfRarXgB6WQzd/j63Q6bdK+nB7j0KnRaCCCIMpTE4D2oEql8m1qAvV6/VSr1U5PIJvN+qFjv6fyBIVC4ZfD4XgJAmekC9RqNZROp1+FQqESCCDSBWCVO1EoFC8wOQZpAnjm0Wj0O/xX94H4HNAzotvtNnreFU6lUgllMplAMpnclcvlp8NURC6Xi8BLGc5N9NvtNqpWq6hcLqN8Pn8OLUkAMe/g4EAOG4WzizcTJpPpA6zFIpfL9Ra2I45/IRgM2lKp1LtisXjs9XpvHR4eHimVythF4n78BwAA//8r8OPFAAAABklEQVQDAPCY8Oae0TJxAAAAAElFTkSuQmCC\") 1 23, default";function injectStyle(){var style=document.createElement("style");var ANY=":not(#__cwhr_)";var MODE="html[data-cwhr-mode]";var COMPOSING=MODE+"[data-cwhr-composing]";style.textContent="."+SEL_CLASS+"{outline:1px solid hsl(40 70% 40%) !important;outline-offset:0;}"+MODE+ANY+","+MODE+" "+ANY+"{cursor:"+BUBBLE_CURSOR+" !important;}"+COMPOSING+ANY+","+COMPOSING+" "+ANY+"{cursor:default !important;}";(document.head||document.documentElement).appendChild(style);}function isUnique(sel){try{return document.querySelectorAll(sel).length===1;}catch(e){return false;}}function hasInvisibles(s){for(var i=0;i<s.length;i++){var c=s.codePointAt(i);if(c>0xffff)i++;if(c<=0x1f||c===0x061c||c===0x070f||c===0xad||(c>=0x7f&&c<=0x9f)||c===0x115f||c===0x1160||c===0x180e||(c>=0x200b&&c<=0x200f)||(c>=0x202a&&c<=0x202e)||(c>=0x2060&&c<=0x2064)||(c>=0x2066&&c<=0x2069)||c===0x3164||c===0xfeff||(c>=0xfff9&&c<=0xfffb)||c===0xffa0||(c>=0xe0000&&c<=0xe007f)){return true;}}return false;}function escapeAttr(v){return String(v).replace(/\\/g,"\\\\").replace(/"/g,'\\"');}function selectorFor(el){if(el.id&&!hasInvisibles(el.id)&&isUnique("#"+CSS.escape(el.id))){return"#"+CSS.escape(el.id);}for(var i=0;i<el.attributes.length;i++){var attr=el.attributes[i];if(attr.name.indexOf("data-")===0&&attr.value&&!hasInvisibles(attr.value)){var dataSel="["+attr.name+'="'+escapeAttr(attr.value)+'"]';if(isUnique(dataSel))return dataSel;}}var parts=[];var cur=el;while(cur&&cur!==document.body&&cur.nodeType===1&&parts.length<10){var sel=cur.tagName.toLowerCase();var parent=cur.parentElement;if(parent){var sameTag=[];for(var c=0;c<parent.children.length;c++){if(parent.children[c].tagName===cur.tagName)sameTag.push(parent.children[c]);}if(sameTag.length>1){sel+=":nth-of-type("+(sameTag.indexOf(cur)+1)+")";}}parts.unshift(sel);if(parent&&parent.id&&!hasInvisibles(parent.id)&&isUnique("#"+CSS.escape(parent.id))){parts.unshift("#"+CSS.escape(parent.id));return parts.join(" > ");}cur=parent;}if(cur===document.body){parts.unshift("body");return parts.join(" > ");}return":not(*)";}function descriptorFor(el){var tag="<"+el.tagName.toLowerCase()+">";var idPart=el.id?" #"+el.id:"";var text=visibleText(el).slice(0,60);var textPart=text?' "'+text+'"':"";var section=el.parentElement;while(section&&(!section.id||section.id.indexOf("artifacts-component-root")===0)){section=section.parentElement;}var sectionPart=section&&section.id?" in #"+section.id:"";return(tag+idPart+textPart+sectionPart).slice(0,400);}function textOffset(node,offset){var body=document.body;if(!body)return-1;try{var pre=document.createRange();pre.selectNodeContents(body);pre.setEnd(node,offset);return pre.toString().length;}catch(e){return-1;}}function rangeForOffsets(start,end){var body=document.body;if(!body)return null;var walker=document.createTreeWalker(body,NodeFilter.SHOW_TEXT);var acc=0;var range=document.createRange();var haveStart=false;var t;while((t=walker.nextNode())){var next=acc+t.length;if(!haveStart&&start<next){range.setStart(t,start-acc);haveStart=true;}if(haveStart&&end<=next){range.setEnd(t,end-acc);return range;}acc=next;}return null;}function locateQuote(text,q){var ex=q.exact;if(!ex)return null;var hint=q.startOffset>=0?q.startOffset:0;if(text.slice(hint,hint+ex.length)===ex){return{start:hint,end:hint+ex.length};}var best=-1;var bestScore=-1;var bestDist=Infinity;var scanned=0;for(var idx=text.indexOf(ex);idx!==-1&&++scanned<=1000;idx=text.indexOf(ex,idx+1)){var before=text.slice(Math.max(0,idx-CONTEXT_LEN),idx);var after=text.slice(idx+ex.length,idx+ex.length+CONTEXT_LEN);var sc=0;for(var i=1;i<=q.prefix.length&&i<=before.length;i++){if(q.prefix[q.prefix.length-i]!==before[before.length-i])break;sc++;}for(var j=0;j<q.suffix.length&&j<after.length;j++){if(q.suffix[j]!==after[j])break;sc++;}var dist=Math.abs(idx-hint);if(sc>bestScore||(sc===bestScore&&dist<bestDist)){best=idx;bestScore=sc;bestDist=dist;}}return best===-1?null:{start:best,end:best+ex.length};}function collectLineRects(range,cap){var out=[];var rects=range.getClientRects();for(var i=0;i<rects.length&&out.length<cap;i++){var r=rects[i];if(r.width>0&&r.height>0){out.push(scaledBox(r));}}return out;}function reportTextSel(full){if(!port)return;var sel=window.getSelection();var r=sel&&!sel.isCollapsed&&sel.rangeCount>0?sel.getRangeAt(0):null;if(!r||!document.body||!document.body.contains(r.commonAncestorContainer)){if(hasTextSel){hasTextSel=false;port.postMessage({type:"textClear"});}return;}hasTextSel=true;var br=r.getBoundingClientRect();var msg={type:"textCapture",rect:scaledBox(br),lineRects:collectLineRects(r,80),};if(full){var live=document.body.textContent||"";var so=textOffset(r.startContainer,r.startOffset);var eo=textOffset(r.endContainer,r.endOffset);if(so<0||eo<0||eo<=so){hasTextSel=false;port.postMessage({type:"textClear"});return;}var capped=Math.min(eo,so+EXACT_CAP);if(capped<eo){var hc=live.charCodeAt(capped-1);if(hc>=0xd800&&hc<=0xdbff)capped--;}if(capped<=so){port.postMessage(msg);return;}var pStart=Math.max(0,so-CONTEXT_LEN);var pc=live.charCodeAt(pStart);if(pc>=0xdc00&&pc<=0xdfff)pStart++;var sEnd=Math.min(live.length,capped+CONTEXT_LEN);if(sEnd<live.length){var sc=live.charCodeAt(sEnd-1);if(sc>=0xd800&&sc<=0xdbff)sEnd--;}msg.exact=live.slice(so,capped);msg.prefix=live.slice(pStart,so);msg.suffix=live.slice(capped,sEnd);msg.startOffset=so;msg.endOffset=capped;}port.postMessage(msg);}function clearSelection(){if(selected){selected.classList.remove(SEL_CLASS);selected=null;}}var cursorPending=false;var cursorX=-1;var cursorY=-1;function flushCursor(){cursorPending=false;if(!port)return;var hover=null;if(hoverEl&&hoverEl.nodeType===1&&hoverEl!==document.body&&hoverEl!==document.documentElement){var r=hoverEl.getBoundingClientRect();if(r.width>0||r.height>0){hover=scaledBox(r);}}port.postMessage({type:"cursor",x:scaled(cursorX),y:scaled(cursorY),hover:hover});}function scheduleCursor(){if(!cursorPending){cursorPending=true;requestAnimationFrame(flushCursor);}}function onMouseMove(ev){if(!mode||!port)return;var de=document.documentElement;if(ev.clientX>=de.clientWidth||ev.clientY>=de.clientHeight){cursorX=-1;cursorY=-1;hoverEl=null;scheduleCursor();return;}cursorX=ev.clientX;cursorY=ev.clientY;hoverEl=ev.target;scheduleCursor();}function onMouseLeave(){if(!mode||!port)return;cursorX=-1;cursorY=-1;hoverEl=null;scheduleCursor();}function onClick(ev){if(!port)return;if(!mode){var s=window.getSelection();if(!s||s.isCollapsed)port.postMessage({type:"clickAway"});return;}ev.preventDefault();ev.stopImmediatePropagation();var el=ev.target;if(!el||el.nodeType!==1||el===document.documentElement)return;if(el===document.body&&el.firstElementChild){}clearSelection();selected=el;el.classList.add(SEL_CLASS);var rect=el.getBoundingClientRect();var pinX=rect.width>0?(ev.clientX-rect.left)/ rect.width:0.5;var pinY=rect.height>0?(ev.clientY-rect.top)/ rect.height:0.5;port.postMessage({type:"capture",selector:selectorFor(el).slice(0,1000),textHint:visibleText(el).slice(0,300),descriptor:descriptorFor(el),pinX:Math.min(1,Math.max(0,pinX)),pinY:Math.min(1,Math.max(0,pinY)),clientX:scaled(ev.clientX),clientY:scaled(ev.clientY),rectLeft:scaled(rect.left),rectTop:scaled(rect.top),});}var keyEl=null;var keyAt=-1;function collectBlocks(el,out){for(var c=el.firstElementChild;c&&out.length<2000;c=c.nextElementSibling){var drawn=c.getClientRects().length>0;var own=/^(tr|img|svg|canvas|video|iframe|input|select|textarea|button|pre)$/i.test(c.tagName);for(var n=c.firstChild;n&&!own;n=n.nextSibling)own=n.nodeType===3&&/\S/.test(n.data);if(drawn&&own)out.push(c);var inner=!own||c.querySelector("p,h1,h2,h3,h4,h5,h6,li")?c:null;if(inner&&(drawn||getComputedStyle(c).display==="contents"))collectBlocks(inner,out);}return out;}function step(by){if(!mode||by===null)return onMouseLeave();var blocks=collectBlocks(document.body,[]);var i=blocks.indexOf(keyEl);if(i<0&&keyEl)i=keyAt;if(i<0)i=blocks.findIndex(function(b){return b.getBoundingClientRect().top>=0;});else i+=by;i=Math.max(0,Math.min(blocks.length-1,i));keyEl=hoverEl=blocks[i]||null;keyAt=i;if(!keyEl)return;keyEl.scrollIntoView({block:"nearest",inline:"nearest",behavior:"instant"});cursorX=cursorY=0;scheduleCursor();var tag=keyEl.tagName.toLowerCase();var label=keyEl.getAttribute("aria-label");var drawn=tag==="svg"||tag==="canvas"||keyEl.getAttribute("role")==="img";var text=(drawn&&label)||visibleText(keyEl)||keyEl.getAttribute("alt")||label||"";port.postMessage({type:"block",text:text.slice(0,300),tag:tag,index:i,count:blocks.length});}function pick(){if(!mode||!keyEl||!keyEl.isConnected)return;var r=keyEl.getBoundingClientRect();var nothing=function(){};onClick({target:keyEl,clientX:Math.max(0,r.left)+Math.min(12,r.width/ 2),clientY:Math.max(0,r.top)+Math.min(12,r.height/ 2),preventDefault:nothing,stopImmediatePropagation:nothing,});}function reportRects(){rafPending=false;if(!port)return;if(selected){var sr=scaledBox(selected.getBoundingClientRect());port.postMessage({type:"selRect",left:sr.x,top:sr.y,w:sr.w,h:sr.h,found:(sr.w>0||sr.h>0)&&document.documentElement.contains(selected),});}var rects=[];for(var i=0;i<pins.length;i++){var p=pins[i];var el=null;try{el=document.querySelector(p.selector);}catch(e){el=null;}if(!el){rects.push({id:p.id,x:0,y:0,found:false});continue;}var r=el.getBoundingClientRect();if(r.width===0&&r.height===0){rects.push({id:p.id,x:0,y:0,found:false});continue;}rects.push({id:p.id,x:scaled(r.left+p.pinX*r.width),y:scaled(r.top+p.pinY*r.height),found:true,});}var quoteRects=[];if(quotes.length>0){var live=null;for(var qi=0;qi<quotes.length;qi++){var q=quotes[qi];var qr=quoteRanges[q.id];if(qr===undefined){if(live===null){live=(document.body&&document.body.textContent)||"";}var loc=locateQuote(live,q);qr=(loc&&rangeForOffsets(loc.start,loc.end))||null;quoteRanges[q.id]=qr;}var qlr=qr?collectLineRects(qr,80):[];quoteRects.push(qlr.length>0?{id:q.id,found:true,lineRects:qlr}:{id:q.id,found:false,lineRects:[]});}}if(revealId!==null&&!revealed&&reveal())return reportRects();sentScrollY=window.scrollY||0;port.postMessage({type:"rects",rects:rects,quoteRects:quoteRects,scrollY:sentScrollY,reveal:revealId,});}var revealId=null;var revealed=false;function endReveal(){revealId=null;}function revealAgain(){revealed=false;scheduleRects();}function reveal(){var pin=pins.find(function(p){return p.id===revealId;});var range=quoteRanges[revealId];var el=null;try{el=pin?document.querySelector(pin.selector):range&&range.startContainer.parentElement;}catch(e){return;}if(!el||(pin?el:range).getBoundingClientRect().height===0)return;revealed=true;function spot(){var r=(pin?el:range).getBoundingClientRect();return{x:r.left+(pin?pin.pinX*r.width:1),y:r.top+(pin?pin.pinY*r.height:1),};}var at=spot();if(el.contains(document.elementFromPoint(at.x,at.y)))return;function centre(scroller,style,r){var p=spot();var locked=/hidden|clip/;var movesX=!locked.test(style.overflowX)&&(p.x<r.left||p.x>r.right);scroller.scrollBy({left:movesX?p.x-(r.left+r.right)/ 2:0,top:locked.test(style.overflowY)?0:p.y-(r.top+r.bottom)/ 2,behavior:"instant",});}var root=document.documentElement;for(var box=el;box!==root;box=box.parentElement){var own=getComputedStyle(box);if(box!==el||!pin)centre(box,own,box.getBoundingClientRect());if(own.position==="fixed")return true;}var page=getComputedStyle(root).overflow==="visible"?document.body:root;centre(window,getComputedStyle(page),new DOMRect(0,0,window.innerWidth,window.innerHeight));return true;}function scheduleRects(){if(rafPending)return;rafPending=true;var done=false;function run(){if(done)return;done=true;reportRects();}requestAnimationFrame(run);setTimeout(run,150);}var sentScrollY=0;function scheduleAnchoredRects(){if(selected||pins.length>0||quotes.length>0)scheduleRects();}function setMode(on){mode=!!on;document.documentElement.toggleAttribute("data-cwhr-mode",mode);if(!mode){hoverEl=keyEl=null;clearSelection();}}function setComposing(open){document.documentElement.toggleAttribute("data-cwhr-composing",!!open);}function onPortMessage(ev){var data=ev.data;if(!data)return;if(data.type==="mode")setMode(data.on);else if(data.type==="composing")setComposing(data.open);else if(data.type==="chordLive")chordLive=!!data.on;else if(data.type==="step")step(data.by);else if(data.type==="pick")pick();else if(data.type==="reveal"){revealId=data.id;revealed=false;reportRects();}else if(data.type==="pins"){pins=Array.isArray(data.pins)?data.pins:[];scheduleRects();}else if(data.type==="quotes"){quotes=Array.isArray(data.quotes)?data.quotes:[];quoteRanges=Object.create(null);scheduleRects();}else if(data.type==="clearSelection"){clearSelection();}else if(data.type==="clearTextSel"){var ts=window.getSelection();if(ts)ts.removeAllRanges();hasTextSel=false;}else if(data.type==="restoreScroll"){var ry=Number(data.y);if(isFinite(ry)&&ry>0){window.scrollTo(0,ry);window.addEventListener("load",function(){window.scrollTo(0,ry);});}}}function start(){injectStyle();var channel=new _MessageChannel();port=channel.port1;port.onmessage=onPortMessage;_topPost({type:READY_TYPE,token:"f8510d76-865f-4a5b-a65c-7917cc19f230"},"*",[channel.port2]);document.addEventListener("mousemove",onMouseMove,true);document.documentElement.addEventListener("mouseleave",onMouseLeave);document.addEventListener("click",onClick,true);function onSelCommit(){reportTextSel(true);}document.addEventListener("mouseup",onSelCommit,true);document.addEventListener("keyup",onSelCommit,true);document.addEventListener("selectionchange",function(){var s=window.getSelection();if(hasTextSel&&(!s||s.isCollapsed))reportTextSel(false);});document.addEventListener("keydown",function(ev){if(ev.key==="Escape"&&port)port.postMessage({type:"dismiss"});if(chordLive&&port&&ev.altKey){var t=ev.composedPath?ev.composedPath()[0]:ev.target;var editable=!!t&&(t.isContentEditable===true||t.tagName==="INPUT"||t.tagName==="TEXTAREA"||t.tagName==="SELECT");if(!editable&&ev.code==="KeyC"&&!ev.metaKey&&!ev.ctrlKey&&!ev.shiftKey)ev.preventDefault();if(!ev.repeat){port.postMessage({type:"chord",key:ev.key,code:ev.code,meta:ev.metaKey,ctrl:ev.ctrlKey,shift:ev.shiftKey,composing:ev.isComposing===true,editable:editable,});}}},true);var textSelPending=false;function scheduleTextSel(){if(textSelPending)return;textSelPending=true;requestAnimationFrame(function(){textSelPending=false;reportTextSel(false);});}function onLayoutChange(){scheduleRects();if(mode&&hoverEl)scheduleCursor();if(hasTextSel)scheduleTextSel();}window.addEventListener("scroll",onLayoutChange,true);window.addEventListener("resize",onLayoutChange);window.addEventListener("resize",revealAgain);window.addEventListener("load",revealAgain);["wheel","pointerdown","mousedown","keydown"].forEach(function(type){window.addEventListener(type,endReveal,{capture:true,passive:true});});var observer=new MutationObserver(function(){quoteRanges=Object.create(null);scheduleAnchoredRects();if(hasTextSel)scheduleTextSel();});function observe(){if(document.body)observer.observe(document.body,{childList:true,subtree:true});}if(document.body)observe();else document.addEventListener("DOMContentLoaded",observe);setInterval(function(){if((window.scrollY||0)!==sentScrollY)scheduleRects();else scheduleAnchoredRects();},2000);}if(document.readyState==="loading"){document.addEventListener("DOMContentLoaded",start);}else{start();}})();
</script>
<meta charset="utf-8">
<title>Mon site</title>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{--bg:#f5f4f0;--panel:#fff;--ink:#1f1f1c;--muted:#6b6a64;--line:#dcdad2;--accent:#c4552d;--accent-ink:#fff;--code-bg:#fbfaf7}
@media (prefers-color-scheme:dark){:root{--bg:#17171a;--panel:#212125;--ink:#ecebe6;--muted:#9a9990;--line:#34343a;--accent:#e8714a;--accent-ink:#17171a;--code-bg:#1b1b1f}}
*{box-sizing:border-box}
html,body{height:100%}
body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.4 system-ui,-apple-system,"Segoe UI",sans-serif}
#app{height:100%;display:flex;flex-direction:column}
button{font:inherit;cursor:pointer;border:1px solid var(--line);background:var(--panel);color:var(--ink);padding:7px 12px;border-radius:7px}
button:hover{border-color:var(--accent)}
button.primary{background:var(--accent);color:var(--accent-ink);border-color:var(--accent);font-weight:600}
iframe{flex:1;width:100%;border:0;background:#fff;min-height:0}
.adminlink{position:fixed;right:10px;bottom:10px;font-size:12px;color:var(--muted);background:var(--panel);border:1px solid var(--line);border-radius:20px;padding:3px 10px;text-decoration:none;opacity:.6}
.adminlink:hover{opacity:1;color:var(--accent)}
.empty{margin:auto;text-align:center;padding:2rem;max-width:420px}
.empty h1{font-size:24px;margin:0 0 8px}.empty p{color:var(--muted);margin:0}
.login{margin:auto;width:min(360px,92vw);background:var(--panel);border:1px solid var(--line);border-radius:12px;padding:24px}
.login h1{font-size:20px;margin:0 0 4px}.login p{color:var(--muted);margin:0 0 14px;font-size:14px}
.login input{width:100%;font:inherit;padding:9px 11px;border-radius:7px;border:1px solid var(--line);background:var(--bg);color:var(--ink);margin-bottom:10px}
.login .row{display:flex;gap:8px}
.err{color:#d33;font-size:13px;min-height:18px;margin-top:8px}
header{display:flex;align-items:center;gap:8px;padding:10px 14px;border-bottom:1px solid var(--line);background:var(--panel);flex-wrap:wrap}
header h1{font-size:17px;margin:0;margin-right:auto}header h1 span{color:var(--accent)}
.badge{font-size:12px;padding:3px 9px;border-radius:20px;border:1px solid var(--line);color:var(--muted)}
.badge.ok{color:#2a8a4a;border-color:#2a8a4a}.badge.dirty{color:var(--accent);border-color:var(--accent)}
.admin main{flex:1;min-height:0;display:grid;grid-template-columns:1fr 1fr}
.pane{display:flex;flex-direction:column;min-width:0;min-height:0}
.pane+.pane{border-left:1px solid var(--line)}
.bar{display:flex;align-items:center;gap:6px;padding:7px 10px;border-bottom:1px solid var(--line);background:var(--panel)}
.tab{border:0;border-bottom:2px solid transparent;border-radius:0;background:none;padding:4px 10px;font-weight:600;color:var(--muted)}
.tab.active{color:var(--accent);border-bottom-color:var(--accent)}
textarea{flex:1;width:100%;resize:none;border:0;outline:0;padding:12px;background:var(--code-bg);color:var(--ink);font:13.5px/1.55 ui-monospace,"SF Mono",Menlo,Consolas,monospace;tab-size:2;white-space:pre;overflow:auto}
.msg{font-size:13px;color:var(--muted);padding:7px 14px;border-top:1px solid var(--line);background:var(--panel);min-height:32px}
.mt{display:none}
@media (max-width:820px){
 .admin main{grid-template-columns:1fr}.pane+.pane{display:none;border-left:0}
 .admin.prev .pane:first-child{display:none}.admin.prev .pane+.pane{display:flex}.mt{display:inline-block}
}
</style>
<style>.__cwhr-sel{outline:1px solid hsl(40 70% 40%) !important;outline-offset:0;}html[data-cwhr-mode]:not(#__cwhr_),html[data-cwhr-mode] :not(#__cwhr_){cursor:url("data:image/svg+xml,%3Csvg%20xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg'%20width%3D'24'%20height%3D'24'%20viewBox%3D'0%200%2024%2024'%3E%3Cpath%20d%3D'M12%20.5h0A11.5%2011.5%200%200%201%2023.5%2012v0A11.5%2011.5%200%200%201%2012%2023.5H2.5a2%202%200%200%201-2-2V12A11.5%2011.5%200%200%201%2012%20.5Z'%20fill%3D'%23fff'%20stroke%3D'rgba(0%2C0%2C0%2C0.22)'%20stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E") 1 23, url("data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAACjklEQVR4AbRWS2gaURR9TGpiFTUEWpKQkA+EruqizWcRSBRT/G8KKpXiyo0ra1fVNiDFLmypFUo3iht/iO4Uay1FGwtFECl1p6KWLly4CGqrSMTY+wRFQ7WhGYd7Zu697845b+7M8B6BJh+UxcXFG3a7XeTxeHQAC+C12+1+ZLPZhHgMbp8FjLWxAkaj8U48Hg8lEomfIpEoLBaLLTKZTAd4LJFI3kD8HsZ+xGKxoMFgYI9T+JvAtUAg8FylUn3hcDj8ra0t6vLyMmKxWIhCofSAfZyDMRqXy+Wr1eqvPp/vKYjMAEZsRMDpdN6MRCKf+Xz+8cbGBm2kckIAtXShUGgKh8Mnfr9/Ybh0IKDT6a4vLS19EggE+wwGY7jmUj6TyUTQyv35+fmP0MbBexkISKVS+97e3u1LsU0oAo67Go3G1i/pCZjN5t3Nzc0H/zPzPlH/ip8EWvbQYrHs4hwWmN3e3n62traGfZy7MtbX12fYbPYTIKIQOzs7C6urq/cgINVWVlaO4EtjEXq9nken06mksgMZtJthtVp5xNzcHBsEIEWu0Wg0RKVS2USz2WTigFx6hPCkMTfRarXgB6WQzd/j63Q6bdK+nB7j0KnRaCCCIMpTE4D2oEql8m1qAvV6/VSr1U5PIJvN+qFjv6fyBIVC4ZfD4XgJAmekC9RqNZROp1+FQqESCCDSBWCVO1EoFC8wOQZpAnjm0Wj0O/xX94H4HNAzotvtNnreFU6lUgllMplAMpnclcvlp8NURC6Xi8BLGc5N9NvtNqpWq6hcLqN8Pn8OLUkAMe/g4EAOG4WzizcTJpPpA6zFIpfL9Ra2I45/IRgM2lKp1LtisXjs9XpvHR4eHimVythF4n78BwAA//8r8OPFAAAABklEQVQDAPCY8Oae0TJxAAAAAElFTkSuQmCC") 1 23, default !important;}html[data-cwhr-mode][data-cwhr-composing]:not(#__cwhr_),html[data-cwhr-mode][data-cwhr-composing] :not(#__cwhr_){cursor:default !important;}</style></head>
<body id="artifacts-component-root-html">
<div id="app" class="admin"></div>
<!-- Site actuellement publié : ce bloc est réécrit automatiquement quand tu cliques sur « Publier mon site » -->
<script type="application/json" id="pub">{"html":"","css":"body{font-family:system-ui,sans-serif;background:#f0ece4;color:#222;display:grid;place-items:center;min-height:100vh;margin:0}\nmain{text-align:center;padding:2rem}\nbutton{padding:.6rem 1.2rem;border:0;border-radius:8px;background:#c4552d;color:#fff;font-size:1rem;cursor:pointer}","js":"var n=0;\ndocument.getElementById(\"btn\").onclick=function(){\n  n++;\n  document.getElementById(\"out\").textContent=\"Clics : \"+n;\n};","t":1796948339653}</script>
<script>
(function(){
 var HASH='d403739344ea5b6ef310ce83205a40003a914b9edfda510b988940415ddf0fe4'; // SHA-256 du code admin
 var FALLBACK=4000685483207374; // empreinte de secours si SHA-256 indisponible
 var DKEY='wf:draft',PKEY='wf:published',SKEY='wf:auth';
 var app=document.getElementById('app');
 var published=null,draft=null,tab='html',timer=null;
 var starter={
  html:'<main>\n  <h1>Bienvenue !</h1>\n  <p>Ceci est mon site. Modifie-le depuis la page administrateur.</p>\n  <button id="btn">Clique-moi</button>\n  <p id="out"></p>\n</main>',
  css:'body{font-family:system-ui,sans-serif;background:#f0ece4;color:#222;display:grid;place-items:center;min-height:100vh;margin:0}\nmain{text-align:center;padding:2rem}\nbutton{padding:.6rem 1.2rem;border:0;border-radius:8px;background:#c4552d;color:#fff;font-size:1rem;cursor:pointer}',
  js:'var n=0;\ndocument.getElementById("btn").onclick=function(){\n  n++;\n  document.getElementById("out").textContent="Clics : "+n;\n};'
 };
 function clone(o){return JSON.parse(JSON.stringify(o))}
 function store(k,v,s){try{(s?sessionStorage:localStorage).setItem(k,v)}catch(e){}}
 function read(k,s){try{return (s?sessionStorage:localStorage).getItem(k)}catch(e){return null}}
 function valid(d){return d&&typeof d.html==='string'}
 function same(a,b){return !!a&&!!b&&a.html===b.html&&a.css===b.css&&a.js===b.js}
 function build(s){
  return '<!DOCTYPE html><html><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><style>'+
   s.css.replace(/<\/style/gi,'<\\/style')+'</style></head><body>'+s.html+'<script>'+s.js.replace(/<\/script/gi,'<\\/script')+'<\/script></body></html>';
 }
 function frame(s){var f=document.createElement('iframe');f.title='Site';f.setAttribute('sandbox','allow-scripts allow-modals allow-forms allow-popups');f.srcdoc=build(s);return f}

 // Version publiée : la plus récente entre celle intégrée au fichier et celle de ce navigateur
 (function(){
  var emb=null,loc=null;
  try{emb=JSON.parse(document.getElementById('pub').textContent)}catch(e){}
  try{loc=JSON.parse(read(PKEY)||'null')}catch(e){}
  var best=valid(emb)?emb:null;
  if(valid(loc)&&(!best||(loc.t||0)>(best.t||0)))best=loc;
  if(best)published={html:best.html,css:best.css||'',js:best.js||'',t:best.t||0};
 })();

 function route(){
  clearTimeout(timer);
  if(location.hash==='#admin')return read(SKEY,true)==='1'?adminView():loginView();
  visitorView();
 }

 function visitorView(){
  app.className='';app.innerHTML='';
  if(published)app.appendChild(frame(published));
  else app.innerHTML='<div class="empty"><h1>Site bientôt disponible</h1><p>Aucun contenu n’a encore été publié.</p></div>';
  var a=document.createElement('a');a.className='adminlink';a.href='#admin';a.textContent='Admin';app.appendChild(a);
 }

 function fallbackHash(s){
  var h1=0xdeadbeef,h2=0x41c6ce57;
  for(var i=0,ch;i<s.length;i++){ch=s.charCodeAt(i);h1=Math.imul(h1^ch,2654435761);h2=Math.imul(h2^ch,1597334677)}
  h1=Math.imul(h1^(h1>>>16),2246822507)^Math.imul(h2^(h2>>>13),3266489909);
  h2=Math.imul(h2^(h2>>>16),2246822507)^Math.imul(h1^(h1>>>13),3266489909);
  return 4294967296*(2097151&h2)+(h1>>>0);
 }
 async function checkCode(v){
  if(window.crypto&&crypto.subtle){
   var buf=await crypto.subtle.digest('SHA-256',new TextEncoder().encode(v));
   return Array.prototype.map.call(new Uint8Array(buf),function(b){return ('0'+b.toString(16)).slice(-2)}).join('')===HASH;
  }
  return fallbackHash(v)===FALLBACK;
 }

 function loginView(){
  app.className='';
  app.innerHTML='<div class="login"><h1>Espace administrateur</h1><p>Entre le code d’accès.</p>'+
   '<input id="pw" type="password" placeholder="Code d’accès" autocomplete="off" aria-label="Code d’accès">'+
   '<div class="row"><button class="primary" id="go">Entrer</button><button id="back">Retour au site</button></div><div class="err" id="err"></div></div>';
  var pw=document.getElementById('pw');pw.focus();
  async function tryLogin(){
   var err=document.getElementById('err');err.textContent='';
   try{if(await checkCode(pw.value)){store(SKEY,'1',true);adminView()}else{err.textContent='Code incorrect.';pw.select()}}
   catch(e){err.textContent='Vérification impossible.'}
  }
  document.getElementById('go').onclick=tryLogin;
  pw.onkeydown=function(e){if(e.key==='Enter')tryLogin()};
  document.getElementById('back').onclick=function(){location.hash=''};
 }

 function adminView(){
  if(!draft){var d=null;try{d=JSON.parse(read(DKEY)||'null')}catch(e){}draft=valid(d)?d:(published?clone(published):clone(starter))}
  app.className='admin';
  app.innerHTML='<header><h1>Web<span>Forge</span> · administration</h1><span class="badge" id="badge"></span>'+
   '<button class="mt" id="mt">Aperçu</button><button id="view">Voir le site visiteur</button><button id="out">Déconnexion</button>'+
   '<button class="primary" id="pubbtn">Publier mon site</button></header>'+
   '<main><section class="pane"><div class="bar"><button class="tab" data-t="html">HTML</button><button class="tab" data-t="css">CSS</button><button class="tab" data-t="js">JS</button></div>'+
   '<textarea id="code" spellcheck="false" autocapitalize="off" autocomplete="off" aria-label="Éditeur de code"></textarea></section>'+
   '<section class="pane"><div class="bar"><strong>Aperçu en direct</strong></div><div id="pv" style="flex:1;display:flex;min-height:0"></div></section></main>'+
   '<div class="msg" id="msg">Le brouillon est enregistré dans ce navigateur. « Publier » met à jour la page d’accueil et télécharge le fichier à héberger.</div>';
  var code=document.getElementById('code'),pv=document.getElementById('pv'),$=function(i){return document.getElementById(i)};
  function badge(){var b=$('badge'),ok=same(draft,published);b.textContent=!published?'Rien de publié':ok?'À jour ✓':'Modifications non publiées';b.className='badge '+(ok?'ok':'dirty')}
  function preview(){pv.innerHTML='';pv.appendChild(frame(draft))}
  function tabs(){document.querySelectorAll('.tab').forEach(function(t){t.classList.toggle('active',t.dataset.t===tab)});code.value=draft[tab]}
  tabs();preview();badge();
  document.querySelectorAll('.tab').forEach(function(t){t.onclick=function(){tab=t.dataset.t;tabs()}});
  code.oninput=function(){
   draft[tab]=code.value;badge();clearTimeout(timer);
   timer=setTimeout(function(){store(DKEY,JSON.stringify(draft));preview()},400);
  };
  code.onkeydown=function(e){if(e.key==='Tab'){e.preventDefault();var s=code.selectionStart;
   code.value=code.value.slice(0,s)+'  '+code.value.slice(code.selectionEnd);code.selectionStart=code.selectionEnd=s+2;code.oninput()}};
  $('mt').onclick=function(){var p=app.classList.toggle('prev');this.textContent=p?'Code':'Aperçu'};
  $('view').onclick=function(){location.hash=''};
  $('out').onclick=function(){try{sessionStorage.removeItem(SKEY)}catch(e){}location.hash=''};
  $('pubbtn').onclick=function(){publish(badge)};
 }

 function publish(badge){
  var msg=document.getElementById('msg');
  var snap={html:draft.html,css:draft.css,js:draft.js,t:Date.now()};
  store(DKEY,JSON.stringify(draft));
  store(PKEY,JSON.stringify(snap));
  published=snap;badge();
  try{
   var cl=document.documentElement.cloneNode(true);
   cl.querySelector('#app').innerHTML='';
   cl.querySelector('#pub').textContent=JSON.stringify(snap).replace(/</g,'\\u003c');
   var blob=new Blob(['<!DOCTYPE html>\n'+cl.outerHTML],{type:'text/html'});
   var a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download='index.html';
   document.body.appendChild(a);a.click();a.remove();
   setTimeout(function(){URL.revokeObjectURL(a.href)},2000);
   msg.textContent='Publié ✓ La page d’accueil est à jour sur cet appareil. Le fichier index.html téléchargé contient ton site : envoie-le sur ton hébergement pour que tout le monde le voie.';
  }catch(e){msg.textContent='Publié sur cet appareil, mais le téléchargement du fichier a échoué.'}
 }

 window.addEventListener('hashchange',route);
 route();
})();
</script>


</body></html>
