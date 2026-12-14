# Testing

Chromium smoke test: Two PNG inputs; ordered ZIP entries; strip dimensions 100 × 89, green strip pixel; watermark keeps 100 × 80; ZIP CRC validation; language switch.

390 px viewport checked for horizontal overflow. No page errors observed. HTML loaded using browser automation in an isolated document because navigation was restricted. Direct file opening, localStorage persistence, large batch stress tests and cross-browser behavior are not fully verified.
