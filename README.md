# Trust tier-klip til FreakyVille

Et plugin til Claude Code, der gennemgår dine Minecraft-optagelser fra FreakyVille NPrison, finder dine trades og MM, klipper dem og laver færdige YouTube-videoer med tekst, værdi og klips-liste.

Uofficielt. Ikke lavet af eller i samarbejde med FreakyVille.

## Installer

Du skal bruge Windows og Claude Code med et betalt abonnement. Skriv i Claude Code i terminalen:

```text
/plugin marketplace add keystrokemc/trust-tier
/plugin install trust-tier@trust-tier
```

Start en ny session, og skriv `/trust-tier:setup`. Den henter ffmpeg, hvis det mangler, og spørger, hvor dine klip ligger.

## Kommandoer

| Kommando | Gør |
|---|---|
| `/trust-tier:commands` | Viser en oversigt over alle kommandoer og dine indstillinger |
| `/trust-tier:setup` | Opsætning: mapper, trust tier og antal klips pr. video |
| `/trust-tier:klip` | Laver videoer af klippene i din mappe |
| `/trust-tier:klip test` | Laver kun ét klip, så du kan se stilen først |
| `/trust-tier:klip 6-8` | Bruger en anden type denne ene gang (`1-5` eller `6-8`) |
| `/trust-tier:update` | Skift trust tier, når du stiger |

## Godt at vide

- Dine originale optagelser bliver aldrig ændret.
- Tjek altid videoerne, før du lægger dem op. Claude kan tælle forkert eller misforstå en trade.
- Billeder fra dine optagelser bliver sendt til Claude, også det, der ellers er synligt på skærmen, fx Discord.
- Priserne følger med i `scripts/priser.tsv`. De er spillerbestemte og vejledende, og de er hentet fra FreakyVilles prisliste for NPrison 26. december 2026. Du skal kun logge ind på FreakyVille, hvis en pris mangler, eller listen skal opdateres.
- Pluginet er til rigtige trades.

## Opdater

```text
/plugin marketplace update trust-tier
```

Åbn derefter `/plugin`, vælg **Installed**, og tryk **Update now**.
