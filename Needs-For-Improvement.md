The following is a list of the current shortcomings and needs for improvement of the current state of the extension:

- Substring tracking is not being done. That is, we are not tracking subparts of strings where the first part may be safe for some context and the latter part of the same string may not be safe for some other context.
- Not all possible contexts are being automatically sanitized for at the moment. Other contexts would be CSS, XML, and JSON to name a few, though this is not inclusive of every possible context.

These are on the roadmap for future work, but are not currently done.