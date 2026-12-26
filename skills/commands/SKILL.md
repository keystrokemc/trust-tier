---
name: commands
description: Vis en oversigt over alle Trust tier-kommandoer og brugerens nuværende indstillinger. Brug når brugeren skriver /trust-tier:commands eller spørger, hvilke Trust tier-kommandoer der findes.
---

# Commands

Svar på dansk. Lav kun dette: klip ingen videoer, og ændr ingen indstillinger.

1. Kør `bash "${CLAUDE_PLUGIN_ROOT}/scripts/tt.sh" indstillinger`.
2. Vis tabellen her uændret:

| Kommando | Gør |
|---|---|
| `/trust-tier:commands` | Viser denne oversigt |
| `/trust-tier:setup` | Opsætning: mapper, trust tier og antal klips pr. video |
| `/trust-tier:klip` | Laver videoer af klippene i din mappe |
| `/trust-tier:klip test` | Laver kun ét klip, så du kan se stilen først |
| `/trust-tier:klip 1-5` eller `/trust-tier:klip 6-8` | Bruger den type denne ene gang |
| `/trust-tier:update` | Skift trust tier, når du stiger |

3. Skriv under tabellen kort de nuværende indstillinger: klipmappe, mapper til færdige videoer, trust tier og antal klips pr. video. Er værktøjet ikke sat op, eller fejler trin 1, så skriv i stedet, at man starter med `/trust-tier:setup`.
