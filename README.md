# app-config

Backend addresses that the iOS apps fetch at launch (and when the backend stops answering).
Moving the backend = edit the URLs here, raise `rev` by 1, push; then put the same file on
Рим (k3s configmap `app-config`, served at https://chef.<ip>.sslip.io/app-config/<file>).
The app takes the copy with the highest `rev`, so a stale copy never wins.

- `yourcheff.json` — YourCheff (com.merovingen.jourcheff): bridge, parse, ask, feed
- `animalsfilter.json` — Animals Filter (com.merovingen.animalsfilter): chat
