# S4 Codes source ledger

Initial inventory on 2026-11-26. Each YouTube row records a Short and a longer companion lesson. Both sets of captions were checked for overlap. The Short provides the timestamp and frames for the current guide entry.

| Lesson | Short | Companion video | Status |
| --- | --- | --- | --- |
| Singleton | aIxgMyHAF08 | z1TxTAnm3vk | DP-01 |
| Prototype | 5DdYATFy9mY | _KiZu1tfoYk | DP-02 |
| Builder | CypKfWiypc4 | BhdAbOuXcYA | DP-03 |
| Abstract Factory | SA6s99V2LiU | hOSfktmY1Hw | DP-04 |
| Factory | GfGGPPxdKjo | oRrbdZ7iSgs | DP-05 |
| Adapter | NnkaDratIaw | F1u6hXNSd2M | DP-06 |
| Bridge | wiL65LA9xc0 | YeAVudES-pA | DP-07 |
| Composite | g6Q_OwN9n84 | 8rn8ASKXWoE | DP-08 |

The [Instagram Reels backlog](instagram-backlog.md) records 77 Reels found in the signed-in grid on 2026-11-26. Direct Reel URLs worked with yt-dlp. The initial review is complete. Five Reels match existing YouTube pattern lessons, and six posts did not contain applicable code guidance.

The 2026-12-03 review added three Shorts, three companion uploads, and three matching Reels. Reels matched their Shorts in sampled frames and source descriptions.

## Weekly intake

- Compare the signed-in Instagram Reels grid with the backlog when browser access is available. A public profile response may omit the grid. Process pending backlog entries newest first alongside new posts, and update each status when reviewed. Use the direct Reel URLs with yt-dlp.

- Enumerate both YouTube tabs with `yt-dlp --flat-playlist --dump-json URL`. Record a post only after reviewing its evidence or marking why it is pending. Compare companion versions before drafting a separate entry.
- For YouTube downloads, the initial run used `~/.local/bin/yt-dlp --js-runtimes "node:$(command -v node)" --remote-components ejs:github --write-subs --write-auto-subs --sub-langs en-orig -f 'bv*[height<=1080]+ba/b' URL`. Save outputs in a local cache outside the repository.
- Use timed captions when they are available. For uncaptioned files, convert audio with `ffmpeg -i video.mp4 -ar 16000 -ac 1 -c:a pcm_s16le audio.wav` and run `whisper-cli -m ~/.cache/code-tips-skill/models/ggml-base.en.bin -f audio.wav -ovtt`. Extract frames around the example with FFmpeg and inspect the original-resolution crop if a contact sheet is hard to read.
- Check the catalog for the same lesson before adding a rule. Add source timestamps, original before/after examples and conditions for applying the pattern. Use JavaScript only when it makes the behavior clear. Run runnable examples before marking an entry processed.
- When adding or revising a numbered rule, keep its before/after pair current in [Snippets](snippets.md) and update [SKILL.md](../SKILL.md) if its summary changes. Maintain design-pattern examples in [Design Patterns](design-patterns.md), which Snippets links to.
