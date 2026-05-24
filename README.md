1. Open your browser DevTools (F12 or Cmd+Opt+I) → Network tab

2. Reload the ChatGPT page

3. Look for a request to /initialize or one containing statsig in the URL, or search for statsigPayload in the response bodies

4. Open the response and copy the relevant content. The tool accepts:

Clean JSON response ({"feature_gates": ...})
Escaped string with backslashes ("statsigPayload": "{\"feature_gates\":...}")
A raw snippet containing statsigPayload from a JS/HTML bundle




*The tool assumes the Statsig payload arrives on a single line. If for some reason the payload has already been reindented/prefixed with real newlines between properties, step 5a will interpret those newlines as illegal and escape them as \n, fouling up the strings.
*The tool does not deobfuscate opaque numeric IDs. IDs like 330297645 remain opaque because their mapping to semantic names is server-side.
*The tool is designed for Statsig payloads, not for all A/B testing SDKs. It works because Statsig has a specific structure (feature_gates, Dynamic_configs, layer_configs). *Other providers (LaunchDarkly, Optimizely, Split) have different schemes.
*All analysis is local. No network requests are made by the tool. You can verify this by opening DevTools → Network while using it.
