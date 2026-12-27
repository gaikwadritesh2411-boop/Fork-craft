# Marathi Banner Studio (prototype)

A mobile-first, installable PWA workspace designed to sit beside PhotoCraft without changing the editor.

## Current prototype
- Client profiles (name, role, organisation, area, brand colours, design notes).
- Per-client asset library (logo, portrait, reference banner) stored locally in IndexedDB.
- Event brief capture and common social-media output sizes.
- PhotoCraft URL field with iframe/new-tab launch.
- PWA manifest and service-worker shell cache.

## Important boundaries
- This prototype does not yet generate artwork automatically or control PhotoCraft's internal document/layers.
- The PhotoCraft Web build is a separate static deployment. Configure its HTTPS URL in the Editor tab. Embedding requires the host to allow framing.
- Local assets remain in this browser/device. Cloud sync, authentication, AI generation, legacy-font conversion and direct editable-document transfer are future work.
- Keep PhotoCraft's existing app source intact; this prototype lives in its own directory.

## Run
Serve this directory from HTTPS (or localhost), then open it in Android Chrome and choose Install app / Add to Home screen.
