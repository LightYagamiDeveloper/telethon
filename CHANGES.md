# CHANGES del fork

## Provenienza

- Fork: `LightYagamiDeveloper/telethon` (GitHub).
- Upstream: `Lonami/Telethon` su Codeberg, branch `v1`, commit `fe20d3ca` (v1.46.0-7, 2026-12-12).
- Verifica del 2026-12-23: l'upstream `v1` non ha commit più recenti di quelli copiati.
- Licenza MIT e copyright originali (`Copyright (c) 2016-Present LonamiWebs`) invariati.

## Stato dell'upstream

- `v1`: linea ancora mantenuta (manutenzione, aggiornamenti layer e bugfix).
- `v2`: riscrittura separata (ultimo commit 2026-08-26). Cambia 419 file rispetto a v1 e adotta un nuovo layout (`client/src/telethon/_impl`, `_rs`, `types`): non esistono più `telethon.sync`, `telethon.hints`, `telethon.network`, `telethon.sessions` e `telethon.tl` come in v1. Questo fork non adotta v2.
- Mirror GitHub `LonamiWebs/Telethon`: archiviato; lo sviluppo avviene su Codeberg.

## Differenze del fork rispetto all'upstream v1

1. README: attribuzione a Lonami (autore della prima versione) e nota sulla manutenzione GitHub.
2. `asyncio`: `helpers.get_running_loop()` non chiama più `asyncio.get_event_loop()` (deprecato). Riusa il loop già creato per il thread, altrimenti crea un loop con `asyncio.new_event_loop()` e lo registra con `asyncio.set_event_loop()`. Nei punti asincroni (connect, _call, connessioni, mtprotosender) si usa direttamente `asyncio.get_running_loop()`.
3. `datetime.utcnow()` sostituito da `datetime.now(timezone.utc)` (deprecato da Python 3.12).
4. Metadata: `requires-python >= 3.8` (prima `>= 3.5`), classifier da 3.8 a 3.15, extra `[dev]` in `pyproject.toml`; rimossi gli shim per Python < 3.8 (typing 3.5.2, `wait_closed` 3.7); `setup.py` allineato.
5. Type hint di ritorno su `helpers.get_running_loop()`.

## Cosa esiste ancora

Nel fork non è stato rimosso nulla: tutti i moduli v1 restano disponibili (`telethon.client`, `network`, `sessions`, `sync`, `hints`, `tl`, ...). L'API storica v1 è quella usata da catuserbot.
