# Recovery notes / Instrukcja odzyskiwania

<a id="english"></a>
## English

### Scope

This guide records one successful recovery of an AULA Kunlun X5 Ultra mouse that appeared as USB VID/PID `38A6:2F09` after an interrupted mouse firmware update. It uses the manufacturer's web application; it is not a custom flasher and does not cover receiver recovery.

### Before starting

- Connect the mouse directly to the PC by USB-C.
- Put the underside selector in the center **USB** position.
- Disconnect the 2.4 GHz receiver from the PC.
- Use a Chromium browser with WebHID support and the official [AULA HUB settings page](https://hub.aulacn.com/setting).
- Do not proceed if Windows or the browser identifies a different product or PID.

### Recovery procedure

1. On AULA HUB, open **Firmware Tool → L9 Ultra**. The label says L9 Ultra, but the inspected web tool's device chooser also includes the X5 Ultra boot PID.
2. Choose **Authorize Device**. In the native WebHID picker, select only `AULA-X5 Ultra` with VID/PID `38A6:2F09`.
3. Before starting, verify that AULA HUB has selected the boot recovery image for the X5 mouse. The verified vendor package was ID `415`, version `V0.1.26`; it was not receiver firmware.
4. If the device, package, version, or file identity differs from the verified values below, stop. Do not substitute another model's image.
5. Start the vendor update once. Keep the USB cable connected and wait for the final success response; a full progress bar alone is not proof of completion.
6. Verify that Windows sees the mouse again as normal wired PID `38A6:2F08`. A readback on the recovered unit reported `V0.1.26`. Test ordinary mouse operation. Only after normal mode is restored should a regular mouse update be considered.

If the tool stalls, preserve the screen state and current USB IDs. Do not unplug during transfer or repeatedly retry blindly. The inspected boot routine begins at the start of the image; no resume offset was found. The original cause of the failed update remains unknown.

### Verified image identity

- Vendor API package ID: `415`
- Vendor description: `Boot模式回刷固件` (boot-mode flash-back firmware)
- Product/version: AULA X5 Ultra mouse, `V0.1.26`
- File size: `272810` bytes
- SHA-256: `19eca03b1c0607c33317f8f7990120e0113b22195a9d1fa5b6cb8afd740eb131`
- Vendor download endpoint: [AULA BIN package 415](https://hubapi.aulacn.com/user/BIN/getFile/415)

The vendor's BIN listing is selected by VID, PID, and product name. Confirm the current listing and the actual downloaded file; a previously observed ID or hash is not a promise that the vendor endpoint will never change. This repository does not redistribute the binary.

### Mouse and receiver are separate

The X5 mouse and receiver have separate device identities and firmware. The normal wired mouse PID is `38A6:2F08`; its boot/recovery PID is `38A6:2F09`. The 2.4 GHz receiver uses a different PID (`38A6:28F9` in the inspected Hub catalog) and a different firmware family. Do not select or flash receiver firmware while recovering the mouse.

### What was verified

On one physical X5 Ultra, the original AULA web Firmware Tool fetched package 415 and passed it to the original HX `bootDeviceFwUpgrade` SDK routine. The inspected routine validates the image checksum and boot VID/PID, then transmits 60-byte data chunks. For the 272,810-byte package, the recorded run sent 4,547 data blocks (the last carried 50 bytes), then finalized after acknowledgments. The final HID reply had status `0`; AULA HUB reported success; Windows showed normal PID `38A6:2F08`; an SDK readback returned `V0.1.26`.

Offline mock tests exercised the vendor dialog and SDK control flow, checked reconstruction of the exact input image, rejected a corrupted image and a mismatched boot PID, and verified that a dropped final data acknowledgment prevented finalization. A mock does not prove behavior of every physical unit or board revision.

The successful physical run used AULA's own web tool and SDK. It did not use the unrelated 244-byte or 56-byte update paths found in other code branches, and it did not use the WIN 60 SE PhotonLink flasher.

<a id="polski"></a>
## Polski

### Zakres

Instrukcja opisuje jeden udany przypadek odzyskania myszy AULA Kunlun X5 Ultra, która po przerwanym firmware update zgłaszała USB VID/PID `38A6:2F09`. Użyto webowego narzędzia producenta. To nie jest własny flasher i opis nie dotyczy odzyskiwania receivera.

### Przed rozpoczęciem

- Podłącz mysz bezpośrednio do komputera przewodem USB-C.
- Ustaw przełącznik pod myszą w środkowej pozycji **USB**.
- Odłącz receiver 2.4 GHz od komputera.
- Użyj przeglądarki Chromium z WebHID i oficjalnej strony [AULA HUB](https://hub.aulacn.com/setting).
- Nie kontynuuj, jeśli Windows lub przeglądarka pokazują inny produkt albo PID.

### Procedura odzyskiwania

1. W AULA HUB otwórz **Firmware Tool → L9 Ultra**. Etykieta mówi L9 Ultra, ale sprawdzony webowy chooser zawiera też boot PID X5 Ultra.
2. Wybierz **Authorize Device**. W systemowym oknie WebHID wybierz wyłącznie `AULA-X5 Ultra` z VID/PID `38A6:2F09`.
3. Przed startem sprawdź, czy HUB wybrał obraz boot recovery dla myszy X5. Zweryfikowany pakiet producenta to ID `415`, wersja `V0.1.26`; nie jest to firmware receivera.
4. Jeśli urządzenie, pakiet, wersja albo tożsamość pliku różni się od poniższych danych, przerwij. Nie zastępuj obrazu firmware’em innego modelu.
5. Uruchom aktualizację producenta jeden raz. Nie odłączaj kabla i czekaj na końcowe potwierdzenie; sam pasek 100% nie dowodzi poprawnego zakończenia.
6. Sprawdź, czy Windows ponownie widzi mysz w normalnym trybie przewodowym jako `38A6:2F08`. Odczyt po odzyskaniu wskazał `V0.1.26`. Sprawdź zwykłe działanie myszy. Dopiero po powrocie normalnego trybu można rozważyć standardową aktualizację firmware myszy.

Jeśli narzędzie się zawiesi, zachowaj stan ekranu i aktualne identyfikatory USB. Nie odłączaj kabla podczas transferu i nie ponawiaj prób w ciemno. Sprawdzona procedura boot rozpoczyna zapis od początku obrazu; nie znaleziono offsetu wznowienia. Pierwotna przyczyna przerwanej aktualizacji pozostaje nieznana.

### Zweryfikowana tożsamość obrazu

- ID pakietu w API producenta: `415`
- Opis producenta: `Boot模式回刷固件` (firmware do ponownego flashowania w trybie boot)
- Produkt/wersja: mysz AULA X5 Ultra, `V0.1.26`
- Rozmiar: `272810` bajtów
- SHA-256: `19eca03b1c0607c33317f8f7990120e0113b22195a9d1fa5b6cb8afd740eb131`
- Endpoint pobrania producenta: [pakiet 415 AULA BIN](https://hubapi.aulacn.com/user/BIN/getFile/415)

Lista BIN producenta jest dobierana na podstawie VID, PID i nazwy produktu. Sprawdź bieżący wpis oraz skrót faktycznie pobranego pliku. Historyczne ID i hash nie gwarantują, że endpoint producenta nigdy się nie zmieni. Repozytorium nie zawiera binarnego firmware’u.

### Mysz i receiver to osobne urządzenia

Mysz X5 i receiver mają osobne identyfikatory oraz firmware. Normalny przewodowy PID myszy to `38A6:2F08`, a PID boot/recovery — `38A6:2F09`. Receiver 2.4 GHz ma inny PID (`38A6:28F9` w sprawdzonym katalogu HUB) i inną rodzinę firmware. Podczas odzyskiwania myszy nie wybieraj ani nie wgrywaj firmware receivera.

### Co zostało zweryfikowane

Na jednej fizycznej myszy X5 Ultra oryginalny webowy AULA Firmware Tool pobrał pakiet 415 i przekazał go do oryginalnej procedury SDK HX `bootDeviceFwUpgrade`. Sprawdzona procedura waliduje sumę kontrolną obrazu i boot VID/PID, po czym wysyła bloki danych po 60 bajtów. Dla pakietu 272 810 bajtów zapisano 4 547 bloków danych (ostatni zawierał 50 bajtów), a następnie zakończenie po potwierdzeniach. Końcowa odpowiedź HID miała status `0`; AULA HUB zgłosił powodzenie; Windows pokazał normalny PID `38A6:2F08`; odczyt SDK zwrócił `V0.1.26`.

Testy na mocku objęły przepływ oryginalnego dialogu i SDK, zgodność odtworzonego obrazu wejściowego, odrzucenie uszkodzonego obrazu i niezgodnego boot PID oraz brak finalizacji po utracie końcowego potwierdzenia bloku. Mock nie potwierdza zachowania każdej fizycznej myszy ani rewizji płytki.

Udana próba fizyczna użyła własnego webowego narzędzia AULA i SDK. Nie użyto niezwiązanych ścieżek aktualizacji po 244 ani 56 bajtów znalezionych w innych gałęziach kodu ani flashera PhotonLink dla WIN 60 SE.

<a id="technical-findings"></a>
## Technical findings / Ustalenia techniczne

### Why the ordinary Hub view missed the boot device

The regular device catalog listed X5 application PID `0x2F08` but did not include boot PID `0x2F09`; the ordinary device-add path therefore filtered the boot device out. The separate web Firmware Tool has its own WebHID chooser, which explicitly includes `0x2F09`. The recovery screen is under **Firmware Tool → L9 Ultra** even though the chooser also supports X5 Ultra.

### Recovery protocol observed in the original HX SDK

- The boot recovery entry is `bootDeviceFwUpgrade`.
- It validates the image checksum and boot VID/PID before transfer.
- It sends 60-byte data chunks and finalizes after the acknowledged blocks.
- The image's payload checksum is computed as `0x55555555 - sum(payload bytes)`; the SDK calls it CRC in its logs.
- There is no resume offset in the inspected routine. A missing final data acknowledgment prevents finalization, even if the UI progress appears complete.
- The separate 244-byte signed erase/write path (`updateBin`) and 56-byte `upgrade()` path were traced to other implementations, not the X5 boot recovery call path.

### Why the initial failure happened

The failed normal update was attempted with the underside selector at 2.4 GHz while USB-C was connected. This is a plausible transport ambiguity, but available logs do not show the actual transfer or establish causality. Do not present it as the confirmed root cause.

### Supplied projects and references

- [aula-win60-se-recovery](https://github.com/Hardboiledegg052/aula-win60-se-recovery): WIN 60 SE keyboard with different PID, HID usage, board ID, and firmware. Not compatible; its identity checks are only a general safety example.
- [OpenAula firmware notes](https://github.com/cvanelteren/OpenAula/blob/main/docs/FIRMWARE.md): MINI 60 HE PRO keyboard / SONiX path. Not compatible with X5 mouse.
- [Wireless Device Battery Monitor issue #194](https://github.com/ferloom/Wireless-Device-Battery-Monitor/issues/194): X5 receiver read-only battery interaction on PID `28F9`; not a boot recovery protocol.
- [PhotonLink SDK](https://www.npmjs.com/package/@photon-link/sdk): no demonstrated match to X5 bootloader; do not infer compatibility from its use by another AULA product.
- [aula-hub-mod](https://github.com/hiimgyn/aula-hub-mod): visual desktop-Hub modification using ASAR/preload injection. It is not a HID recovery tool. Passive instrumentation of a disposable application copy was considered, but was not required for the proven web recovery flow.

### Primary vendor references

- [AULA HUB settings / WebHID tool](https://hub.aulacn.com/setting)
- [AULA BIN API: package 415](https://hubapi.aulacn.com/user/BIN/getFile/415)
- The vendor's package-list endpoint is `/user/BIN/binList`; query it for the exact VID, PID, and product name rather than relying on a filename alone.
- Recovery package identification and hashes above are from the locally recorded vendor response and file verification. They should be checked again against the current vendor response before any future write.

## Limitations

- One physical mouse was recovered; board revision and MCU identity were not established.
- Receiver, Bluetooth, and wireless operation were not part of the recorded recovery verification.
- The later normal USB-mode update was user-confirmed, but its version was not captured.
- The root cause of the first interrupted update is unknown.
- Vendor pages, APIs, package IDs, and UI labels can change. If any identity or checksum check differs, stop and seek a fresh vendor-confirmed path.
