# Car Lyrics 0.3.10 — iDrive 8 workaround / solución para ID8

**Community workaround (unofficial).** A community member confirmed successful installation and that lyrics work on an iDrive 8 system. Compatibility with other vehicles and detailed synchronization accuracy have not yet been independently verified.

## Who this helps

MGU Store users trying to install Car Lyrics (aref_carlyrics) 0.3.10 who see:

```text
Failed: more than the expected 67108864 bytes
```

In the reported case the initial build actually failed first:
```text
ValueError: MainApp family is unknown or ambiguous; a host build requires --target-hmi ID7 or ID8
```
The updater then retried with the whole AQ_MGU repository and hit the 64 MiB download limit. Free disk space or GitHub sign-in does not address that particular build error.

## Installation (ID8 only)

With the vehicle parked:

1. Open MGU Store → Sources → Add source.
2. Enter `snow1226-code/car-lyrics-id8` as the GitHub repository and select the **main** branch.
3. Keep your existing sources enabled. Refresh the catalog.
4. In Store select Car Lyrics 0.3.10 **from this new source** and install it.
5. If the Store proposes unexpected shared-component changes, stop and review. Test Car Lyrics and your other apps separately.

No firmware update, global download-limit change, or replacement of MGU Store is required by this workaround. Do not use this catalog on ID7. Third-party software is not endorsed by BMW. No guarantee of compatibility; use the display only when safe.

## Technical fix

Based on [AQ_MGU commit 538cedb](https://github.com/tiraUnderCode23/AQ_MGU/tree/538cedbcd2cd3e34ed2ea653756b1ba423c90835). The isolated catalog contains just Car Lyrics and its shared build files (~2.4 MB uncompressed).

- `mguHmi: ["ID8"]`
- `build.args: ["{id}", "--target-hmi", "ID8"]`

The upstream build script already supports this flag. The on-unit updater still supplies the SDK donor. No BMW SDK or firmware is included. Original selected source files and license notices are unchanged. Version remains 0.3.10; this is not a new official app release.

### Validation

- Original source blobs and published repository files verified by Git SHA-1.
- Catalog paths and explicit ID8 target selection checked.
- Successful installation and working lyrics confirmed by a community member on iDrive 8.
- Not yet verified: detailed timing accuracy, regression testing of other installed apps, or other head-unit configurations.

## Español

Si Car Lyrics 0.3.10 falla con el error de 67108864 bytes y el log muestra que falta `--target-hmi ID8`, este repositorio ofrece una solución específica para iDrive 8.

Con el vehículo estacionado, abre MGU Store → Sources → Add source, agrega `snow1226-code/car-lyrics-id8`, rama **main**, y selecciona Car Lyrics desde nuestra fuente. No borres tus otras fuentes ni aceptes cambios inesperados de componentes compartidos. La instalación y el funcionamiento de las letras fueron confirmados por un usuario de iDrive 8. Todavía falta validar otros vehículos y realizar pruebas adicionales.

## Credits / créditos

Original Car Lyrics by Aref; port and shared tooling by AQ_MGU and its contributors. All original license files and notices from the selected source paths are retained. This independent workaround is not an official release. Please check upstream for newer fixes before using it.
