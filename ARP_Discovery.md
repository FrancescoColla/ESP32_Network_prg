# Risposte UDP setup e tabella ARP

## Problema
Le richieste di discovery (`<**&>`) arrivano in broadcast sulla porta `udp_setup_port` (54323).
Rispondere in unicast fallisce spesso perché l'IP del mittente non è nella tabella ARP della scheda,
quindi lo stack lwIP non conosce il MAC di destinazione e il pacchetto va perso.

## Soluzione
Tutte le risposte su `udp_setup` passano da `udp_setup_reply()` in [src/main.cpp](src/main.cpp):

1. Ricezione del pacchetto, lettura di `udp_setup.remoteIP()`.
2. `arp_is_resolved()` cerca l'IP nella tabella ARP (`etharp_get_entry`, sotto `LOCK_TCPIP_CORE`).
3. **Presente** → risposta in unicast.
4. **Assente** → risposta in broadcast (`_WiFi.Broadcast_IP()`) e `arp_request()` (`etharp_request`)
   per risolvere il MAC del mittente, così le risposte successive vanno in unicast.

Il terminatore `\0` è sempre incluso (`length() + 1`).

## Funzioni
| Funzione | Ruolo |
|---|---|
| `active_lwip_netif()` | Restituisce il `netif` lwIP dell'interfaccia STA (`WIFI_STA_DEF`) |
| `arp_is_resolved(addr)` | `true` se l'IP è nella tabella ARP |
| `arp_request(addr)` | Invia una richiesta ARP senza attendere la risposta |
| `udp_setup_reply(tx)` | Sceglie unicast/broadcast e invia la risposta |

## Comandi che usano `udp_setup_reply()`
- `**` – discovery (risposta `<01&...>`)
- `??` – configurazione I/O (risposta `<02&...>`)
- `save` – feedback di salvataggio (`<03&>`)

## Note
- Discovery e comandi arrivano solo dall'interfaccia STA; l'AP serve solo per OTA e configurazione HTTP.
- I messaggi di `udp_work` e `Send_Out_Q_State` restano in broadcast e non usano questa logica.
- Stesso schema del progetto `LED_Strip`.
