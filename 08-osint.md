# OSINT

Ülesandes oli vaja leida fiktiivse võistluskonto avalikest materjalidest vihjeid.

## Lahenduskäik

1. Varasematel kuvatõmmistel leidsime GitHubi repo giro-notes.
2. Vaatasime README faili, commit'e ning Issues vahekaarti. Seal olid Issue #1 ja #2 ning vihje Friday handover.
3. Kui repo kohalik koopia on olemas, saab ajalugu vaadata käsuga:

```bash
git log --all --oneline
git show HEAD
```

Git log näitab muudatuste ajalugu, git show kuvab viimase commit'i sisu. Issues tuleb vaadata GitHubis või säilinud kuvatõmmistel.

Lõplik flag ei ole säilinud.
