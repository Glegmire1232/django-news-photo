# News Photo Authenticity

**Django template tags** for readers of news sites.

## What is it?

Check a photo that is going around before you share it. It embeds the face search widget and ai and deepfake detector widget.

## How do I use it?

1. Copy `faceseek_widgets/` into your project and add it to `INSTALLED_APPS`.
2. Set `FACESEEK_REF = "YOURCODE"` in settings.
3. `{% load faceseek_widgets %}` in a template.

```bash
pytest
```

## Where does my referral code go?

Wherever `YOURCODE` appears. The snippet is:

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## How does it work in this stack?

`{% face_search_widget %}` and `{% ai_detector_widget %}` render the snippets using `settings.FACESEEK_REF`. The HTML builder is plain Python so it is tested without a Django project.

## Anything that can go wrong?

- The tags return marked-safe HTML; the referral code is cleaned first so that stays safe.
- With a CSP middleware, allow https://www.faceseek.online for scripts.

## Is it okay to run searches on anyone?

No. If in doubt, do not share. Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

## Is there more?

Need a managed search backend? FaceSeek publishes its API details at https://www.faceseek.online/resources#api.

## License

MIT
