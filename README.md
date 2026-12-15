# PPA Service - Assistenza remota

Programma di assistenza remota di PPA Service S.A.S. per Windows.

È una versione modificata di [RustDesk](https://github.com/rustdesk/rustdesk) 1.5.5 (commit `c8fcee54fa301850cbe22190e0c2dc38ba4f67bf`),
con [hbb_common](https://github.com/rustdesk/hbb_common) al commit `4aa4ed26519b15ede45ca3fa5b955c687b4cd3ae` incluso in `libs/hbb_common`.
PPA Service non è affiliata a RustDesk né a Purslane Tech Pte. Ltd.

## Modifiche (dicembre 2026)

- nome, logo e icone di PPA Service;
- server di collegamento `supporto.ppaservice.com` e relativa chiave pubblica;
- nessun indirizzo API ricavato dal server predefinito, perché il server open source non ha quel servizio;
- versione per i clienti che riceve soltanto assistenza (file `solo-assistenza.txt` accanto al programma);
- compilazione per il solo Windows 64 bit in `.github/workflows/ppa-windows.yml`.

## Compilare

Su GitHub: Actions, "Client PPA Service per Windows", Run workflow. I due eseguibili sono nell'artifact `ppa-service-windows`.

## Licenza

[AGPL-3.0](LICENCE), come RustDesk.
