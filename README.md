# Inkcheck

Check two colors against WCAG AA text contrast thresholds. Pick colors or paste six-digit hex codes, swap them, and preview the pair at three text sizes.

**Try it** — Set the text to `#999999` on `#FFFFFF`, then select **Find a passing text color**. Inkcheck blends the foreground toward black and white in small steps until the ratio reaches 4.5:1.

Download `index.html` and open it in a browser. No build step or external dependencies.

The checker handles solid sRGB colors only. It compares unrounded ratios and displays two decimal places. Large text means at least 18 pt regular or 14 pt bold.

Built with HTML, CSS and JavaScript with assistance from OpenAI Codex.
