<html>
<body>
<!--StartFragment--><html><head></head><body>
<hr>
<h1>Handling Single Page Application (SPA) Page Changes in Browser Extensions</h1>
<h2>Overview</h2>
<p>Single Page Applications (SPAs) like <strong>GitHub</strong>, <strong>Twitter</strong>, and <strong>YouTube</strong> dynamically update page content without a full page reload. While this enhances user experience, it challenges browser extensions that depend on traditional page load events to execute scripts.</p>
<p>This guide explores common <strong>bad approaches</strong>, explains <strong>why they fail</strong>, and presents a <strong>robust best-practice method</strong> for reliably detecting page changes and executing scripts only when the new content is ready.</p>
<hr>
<h2>Bad Approaches (What NOT to Do)</h2>
<h3>1. Detecting URL Changes with <code inline="">location.href</code> or <code inline="">history.pushState</code></h3>
<h4>Example:</h4>
<pre><code class="language-js">let oldUrl = window.location.href;
setInterval(() =&gt; {
  if (window.location.href !== oldUrl) {
    oldUrl = window.location.href;
    console.log("URL changed, executing script...");
    executeScript();
  }
}, 1000);
</code></pre>
<h4>Why It Fails:</h4>
<ul>
<li>
<p><strong>Race Conditions</strong>: The DOM might not be updated when the URL changes.</p>
</li>
<li>
<p><strong>False Positives</strong>: The URL may change without corresponding content updates.</p>
</li>
<li>
<p><strong>Inconsistent Timing</strong>: It fails on pages with slow rendering.</p>
</li>
</ul>
<h3>2. Fixed Delay with <code inline="">setTimeout</code></h3>
<h4>Example:</h4>
<pre><code class="language-js">let oldUrl = window.location.href;
setInterval(() =&gt; {
  if (window.location.href !== oldUrl) {
    oldUrl = window.location.href;
    setTimeout(() =&gt; {
      console.log("URL changed, executing after delay...");
      executeScript();
    }, 2000);
  }
}, 1000);
</code></pre>
<h4>Why It Fails:</h4>
<ul>
<li>
<p><strong>Unpredictable Load Times</strong>: 2s may be too long or too short.</p>
</li>
<li>
<p><strong>Wastes Resources</strong>: Unnecessary delays and retries.</p>
</li>
<li>
<p><strong>Still Prone to Errors</strong>: No guarantee content is ready.</p>
</li>
</ul>
<h3>3. Polling for Element Existence</h3>
<h4>Example:</h4>
<pre><code class="language-js">function waitForElement(selector, callback) {
  const interval = setInterval(() =&gt; {
    if (document.querySelector(selector)) {
      clearInterval(interval);
      callback();
    }
  }, 500);
}
waitForElement(".article-content", executeScript);
</code></pre>
<h4>Why It Fails:</h4>
<ul>
<li>
<p><strong>False Positives</strong>: The element may be present but not updated.</p>
</li>
<li>
<p><strong>Old Content Persisting</strong>: The DOM might show stale data.</p>
</li>
<li>
<p><strong>Resource-Heavy</strong>: Polling every few ms adds overhead.</p>
</li>
</ul>
<hr>
<h2>Best Practice Approach (The Right Way)</h2>
<h3>Strategy</h3>
<ol>
<li>
<p>Use <strong><code inline="">chrome.webNavigation.onHistoryStateUpdated</code></strong> to detect internal navigation.</p>
</li>
<li>
<p>Use <strong><code inline="">chrome.webRequest.onCompleted</code></strong> to wait until network content finishes loading.</p>
</li>
<li>
<p>Use <strong>message passing</strong> to signal content script only when safe to run.</p>
</li>
</ol>
<h3>Step 1: Detect URL Changes Reliably</h3>
<pre><code class="language-js">chrome.webNavigation.onHistoryStateUpdated.addListener(details =&gt; {
  console.log("URL changed:", details.url);
  tabId = details.tabId;
  currentUrl = details.url;
});
</code></pre>
<ul>
<li>
<p><strong>Benefits</strong>: Captures history API changes typical in SPAs.</p>
</li>
<li>
<p><strong>Avoids</strong>: Unnecessary triggers on hash changes or soft navigation.</p>
</li>
</ul>
<h3>Step 2: Wait for Content Load Completion</h3>
<pre><code class="language-js">chrome.webRequest.onCompleted.addListener((details) =&gt; {
  const parsedUrl = new URL(details.url);
  if (currentUrl &amp;&amp; currentUrl.includes(parsedUrl.pathname) &amp;&amp; tabId) {
    console.log("Content loaded:", parsedUrl.pathname);
    chrome.tabs.sendMessage(tabId, { type: "page-rendered" });
  }
}, {
  urls: ["*://*.github.com/*"] // Customize per domain
});
</code></pre>
<ul>
<li>
<p><strong>Ensures</strong>: Only runs when network request related to current page finishes.</p>
</li>
<li>
<p><strong>Avoids</strong>: Running scripts before DOM is ready.</p>
</li>
</ul>
<h3>Step 3: Execute Script Safely in Content Script</h3>
<pre><code class="language-js">chrome.runtime.onMessage.addListener((req) =&gt; {
  if (req.type === "page-rendered") {
    console.log("Running script on fully rendered page...");
    executeScript();
  }
});
</code></pre>
<ul>
<li>
<p><strong>Isolated</strong>: Keeps logic clean in content script.</p>
</li>
<li>
<p><strong>Controlled</strong>: Ensures scripts run only after background script confirms content has fully loaded.</p>
</li>
</ul>
<hr>
<h2>Summary Table</h2>

Approach | Reliable? | Issues
-- | -- | --
location.href Polling | No | Race conditions, false positives
setTimeout Delay | No | Load time varies, no DOM guarantee
Element Polling | No | Stale content, timing issues
webNavigation + webRequest | Yes | Accurate, event-driven, controlled execution


<hr>
<h2>Real-World Testing</h2>
<p>This method works reliably across:</p>
<ul>
<li>
<p><strong>GitHub</strong> (issues, repositories, commits)</p>
</li>
<li>
<p><strong>Twitter/X</strong> (user profiles, threads)</p>
</li>
<li>
<p><strong>YouTube</strong> (navigating between videos)</p>
</li>
</ul>
<p>If your extension needs consistent, accurate script execution on modern SPAs — this is the method to use.</p>

<h2>Final Thoughts</h2>
<p>Handling SPA changes is a common problem in modern web automation and extensions. Using built-in Chrome APIs to track navigation and network activity provides the most reliable way to ensure your content script runs only when it should — no guesswork, no wasted cycles, just robust execution.</p>
<p><strong>Happy hacking!</strong></p>



