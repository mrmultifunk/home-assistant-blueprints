# Home Assistant Blueprints

Home Assistant automation blueprints maintained by **mrmultifunk**.

## IKEA TRÅDFRI – FUGA-fjernbetjening (Zigbee2MQTT)

**Aktuel version: v1.2.4**

[Se blueprintet](Blueprints/ikea_tradfri_5_button_event.yaml) ·
[Importer i Home Assistant](https://github.com/mrmultifunk/home-assistant-blueprints/blob/main/Blueprints/ikea_tradfri_5_button_event.yaml)

Blueprint til den runde IKEA TRÅDFRI E1524/E1810-fjernbetjening,
som er bygget om til [dansk FUGA-design](https://www.printables.com/model/93848-zigbee-til-danske-kontakter).
Bruger Zigbee2MQTT's `event.*_action`-entitet og kræver ingen ekstra hjælpere.

### Knapper – standardpositionen (midten)

```text
┌─────────────┬─────────────┐
│  ◀ VENSTRE  │  HØJRE ▶    │
├─────────────┴─────────────┤
│       ⏻ TÆND/SLUK        │
├─────────────┬─────────────┤
│  ☀ LYSERE   │  MØRKERE ☼  │
└─────────────┴─────────────┘
```

### Valg af omskifterposition

- **Midten (standard):** Layoutet ovenfor. Venstre pil øverst til
  venstre og tænd/sluk i midten.
- **Venstre:** Tænd/sluk flyttes til øverst venstre, mens venstre
  pil flyttes til midten. Resten ændres ikke.
- **Højre:** Tænd/sluk er øverst venstre. Midterknappen er
  link/parring og kan normalt ikke styre en automation.
  Resten ændres ikke.

Handlingsfelterne refererer altid til **fysisk placering**.
Blueprintet ommapper relevante Zigbee2MQTT-events automatisk efter
den valgte omskifterposition. Korte tryk, lange tryk og slip er
konfigurerbare i deres respektive sektioner, og ubrugte handlinger
kan stå tomme.

**Bemærk:** Layoutet er udledt af billederne af FUGA-fronten,
ikke af en måling på den konkrete ombyggede fjernbetjening.
Bekræft gerne `event_type` under **Udviklerværktøjer → Tilstande**
for `event.lea_fjernbetjening_1_vaeg_action`, mens du trykker
på knapperne én efter én.

### Eksempel: Leas vægkontakt

Her er en eksempelautomation, hvor du selv kan ændre handlingerne.
Den eksisterende automation ændres ikke automatisk.

```yaml
alias: "Lea fjernbetjening på væg"
use_blueprint:
  path: mrmultifunk/ikea_tradfri_5_button_event.yaml
  input:
    remote_event: event.lea_fjernbetjening_1_vaeg_action
    center_click_action:
      - action: switch.toggle
        target:
          entity_id: switch.adaptive_lighting_sleep_mode_lea
    arrow_left_click_action:
      - action: light.toggle
        target:
          entity_id: light.lea_loftslys_lampe
    arrow_right_click_action:
      - action: light.toggle
        target:
          entity_id: light.lea_loftslys_lampe
    brightness_up_click_action:
      - action: light.turn_on
        target:
          entity_id: light.lea_loftslys_lampe
        data:
          brightness_step_pct: 10
    brightness_down_click_action:
      - action: light.turn_on
        target:
          entity_id: light.lea_loftslys_lampe
        data:
          brightness_step_pct: -10
```

*Eksemplet er kun vejledende:* Det tildeler særskilte handlinger
til hver fysisk knap i standardpositionen. Det retter også den
utilsigtede `light.toggle`, der i den oprindelige automation
blev udført ved ethvert knaptryk.

### Fejlfinding – knaptryk tænder ikke lyset

Blueprintet har **ingen handlinger som standard**, og handlinger fra
en tidligere automation overføres ikke automatisk.

Fra **v1.2.4** viser fjernbetjeningsvælgeren kun
`event`-entiteter fra **MQTT-integrationen**, så eksempelvis UniFi Protect
motion-events ikke kan vælges ved en fejl. Zigbee2MQTT-enheder, der er
oprettet gennem MQTT Discovery, vises fortsat.

Hvis en automation modtager en ukendt `event_type`, afslutter den
nu med en forklaring i **Sporing**. Variablerne `raw_button_event`
og `button_event` viser, hvad der blev modtaget og ommappet.

1. Kontrollér at automationsinputtet er
   `event.lea_fjernbetjening_1_vaeg_action`.
2. Vælg **Omskifterens position** svarende til den fysiske kontakt
   (normalt **Midten**).
3. Under **Midten – midterknappen** (eller den knap, der skal tænde
   lyset) vælg handlingen **Lys → Skift**, og peg på den ønskede
   `light.*`-entitet.
4. Gem, og tryk på knappen. Brug **Sporing (Traces)** til at se,
   om triggeren blev modtaget og hvilken `button_event` der blev valgt.
5. Hvis der ikke vises en sporing, kontrollér at
   `event_type` opdateres i **Udviklerværktøjer → Tilstande**
   ved knaptryk.

Fra **v1.2.4** følger event-triggeren Zigbee2MQTT's eksempel med
`to: ~` på event-entiteten, og den ekstra sammenligning af
tidsstempler er fjernet.

### Installation og opdatering

1. Importér YAML-filen via **Indstillinger → Automatiseringer og scener → Blueprints → Importér blueprint**.
2. Opret eller åbn en automation med **IKEA TRÅDFRI – FUGA-fjernbetjening (Zigbee2MQTT) v1.2.4**.
3. Vælg fjernbetjeningens `event.*_action`-entitet og den fysiske omskifterposition.
4. Tildel handlinger til knapperne. Gem og afprøv hver knap.
5. Se automationssporingen, hvis en handling ikke bliver udført.

**Kompatibilitet:** Home Assistant 2024.6.0 eller nyere,
Zigbee2MQTT og en `event.*_action`-entitet.

**Ved opdatering:** De samme tekniske input-ID'er og events bruges
fortsat som i v1.2.0. Eksisterende handlinger og den valgte
omskifterposition bliver bevaret. En genimport er nødvendig
for at få de danske tekster.

---

## Window open - Climate off and restore

**Current version: v1.6.1**

[Open the blueprint](Blueprints/window_open_climate_off.yaml)

- Select one or more contact `binary_sensor` entities with device class `door`, `window`, or `opening` (the generic class used by many contact sensors).
- Turn off the selected climate entity after any selected sensor stays open for the configured time.
- Restore the previous HVAC mode after every selected sensor has remained closed for a configurable delay.
- Set restore delay with a 0–1800-second slider (10-second steps, default 0).
- Restart the restore countdown if any selected door/window opens during that time.
- Choose whether an external or manual thermostat activation is switched off again, or respected.
- Optional `input_text` helper for *exact* previous-HVAC-mode restoration after restarting/reloading Home Assistant.
- Optional fallback mode when no helper is used and a window is still open on restart.
- No helper is required for normal operation, but exact reboot recovery needs a persistent helper.
- Optional Home Assistant persistent notification for a prolonged `unknown` or `unavailable` contact that blocks restoration. Auto-dismisses when sensors recover.

### Install / update

1. Import [the blueprint on GitHub](https://github.com/mrmultifunk/home-assistant-blueprints/blob/main/Blueprints/window_open_climate_off.yaml) through **Settings → Automations & scenes → Blueprints → Import blueprint**.
2. For updates, open the blueprint's three-dot menu and choose **Re-import blueprint**.
3. Reload automations under **Developer Tools → YAML** (or restart Home Assistant).
4. Confirm that the imported blueprint name and description show **v1.6.1**.

**Important:** GitHub updates are not automatically installed in Home Assistant. The version shown in Home Assistant is the locally imported version.

### Unavailable sensor warnings (introduced in v1.6.0)

**Warn about unavailable sensors** (default: On)

When the climate device is already off and waiting to be restored, a
`binary_sensor` remaining `unknown` or `unavailable` can block restoration.
Enable this setting to receive **one persistent Home Assistant notification**
for that fault episode.

**Sensor warning delay** is a slider from **60 to 3600 seconds** in 60-second
steps, defaulting to **600 seconds (10 minutes)**. The delay measures how long
a sensor has remained in the abnormal state. Checks run at least every 30
seconds, so the notification can arrive up to approximately 30 seconds later.

The notification identifies the automation, climate entity and unavailable
sensor(s) by friendly name and entity ID. It uses a fixed notification ID
unique to the automation, avoiding duplicate alerts. It is dismissed
automatically when **all affected sensors recover**, or when the climate
session finishes or is manually overridden.

**Important behavior:**
- No alert while another selected contact is open: that contact also keeps
  the heating off. The alert appears when an abnormal sensor is blocking
  the return to normal operation.
- `unknown` and `unavailable` still block restoration; this option only
  adds diagnostics and **does not bypass a failed contact**.
- Notifications appear in Home Assistant's notification panel, not as
  phone push notifications.
- The monitoring operates during an active, pending restoration only.
  A restart with no saved previous mode (and no suitable fallback) cannot
  reconstruct a past session to warn about it.
- No additional helper is needed for warnings.

### New options in v1.6.1

**Enforce off while window is open** (default: On)

- **On**: If someone or another automation turns on the thermostat while any selected contact is open **or while the restore countdown is running**, the blueprint turns it off again. It continues waiting for all contacts to close and for the delay to complete.
- **Off**: Treat the external activation as an override; release control, discard any pending restoration and leave the thermostat as it was set.

**Persistent HVAC mode helper** (optional)

To reliably restore the exact previous mode after a Home Assistant restart or automation reload:

1. Go to **Settings → Devices & services → Helpers → Create helper → Text**.
2. Create **one text helper per climate automation**, for example `input_text.living_room_window_hvac_mode`. Leave its **initial value unset**; use the default length range with minimum 0.
3. Select that helper in the blueprint's **Persistent HVAC mode helper** input.
4. The blueprint writes the current HVAC mode (e.g. `heat`) before turning off. When normal restoration finishes, or when external control is respected, it writes `none` to clear the pending state.

Home Assistant restores `input_text` values across restarts *only when no fixed initial value is configured*. Re-importing or restarting while a thermostat was already turned off by an older blueprint **cannot recover its former mode retroactively**. Begin with the thermostat in its desired active state and doors/windows closed before first enabling this feature.

**Restart fallback mode** (default: None)

Only relevant when a restart/reload occurs, there is **no stored HVAC mode**, a contact is **still open**, and the thermostat is currently **off**. Selecting `heat`, `auto`, `heat_cool` or `cool` instructs the blueprint to restore that mode after all contacts close and the restore delay expires. Use a mode your thermostat supports.

This is an approximation, **not exact state recovery**. The default `None` avoids unexpectedly switching the thermostat on. Without a persistent helper the blueprint cannot know why the thermostat is off after restart, or whether the window opened and closed while Home Assistant was offline.

### Suggested tests

1. With two windows closed and heating active, open one beyond **Minimum open time**. The thermostat must turn off.
2. Open the second window, close the first. It must remain off until the second closes and **Restore delay** finishes.
3. While either window is open, turn on the thermostat manually. With **Enforce off** on, it must be switched off again; with it off, the blueprint must leave it on and not restore later.
4. To test restart recovery, **configure a dedicated Text helper first**, open a window until the thermostat switches off, restart Home Assistant, then close all windows. The previous mode should be restored after the delay. You can inspect the helper's value in Developer Tools → States (`heat` while pending; `none` after completion).

### Upgrading automations made before multiple-sensor support

If the **Window / door sensors** input is completely blank in an existing
automation even though it appears for a newly created automation, the old
`window_entity` input is probably a **string** rather than the **list**
required by `multiple: true`.

Open that automation's **Edit in YAML** menu and change only the input value:

```yaml
# Before (single string)
window_entity: binary_sensor.living_room_window
```

```yaml
# After (list; one or more sensors)
window_entity:
  - binary_sensor.living_room_window
  - binary_sensor.living_room_door
```

Keep the existing `use_blueprint.path`, other inputs and automation ID
unchanged. Save the automation and reopen the visual editor. Do this once for
each automation created with the original single-sensor blueprint. Re-importing
the blueprint alone does not migrate already saved input values.

### Notes

- The sensor selector is filtered by device class, not by friendly name. Contact sensors without the `door`, `window`, or `opening` device class will not be shown. Check the entity's **Show as** setting if your sensor is missing.

- **New opening triggers still require an opening transition.** Home Assistant startup/reload now additionally attempts recovery based on a saved mode, or starts a new session if a contact is open and the thermostat is active.
- A Home Assistant restart/reload resets any in-progress restore countdown. With a correctly configured `input_text` helper, recovery starts a fresh full restore delay.
- The blueprint intentionally restores only HVAC mode, not other thermostat settings.
- The restore delay defaults to zero to preserve existing behavior. Previous hour/minute/second duration values are still supported by the automation logic, but reselect a slider value when editing your automation.
- If the climate device is still off after closing every window, inspect that automation's **Traces** (trigger, conditions, wait template and climate service call).

## 🎅 Nisseløjer med lyset

[Se blueprintet](Blueprints/nisseloejer.yaml) · [Importer i Home Assistant](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fmrmultifunk%2Fhome-assistant-blueprints%2Fblob%2Fmain%2FBlueprints%2Fnisseloejer.yaml)

### Kom i gang · v1.15.3

1. Importér blueprintet, eller genimportér det, hvis du allerede har en automation.
2. Vælg lamperne, skriv eventuelt **Nissens navn** og gem. **Kør handlinger** starter et besøg med det samme.
3. Nissen kommer som standard cirka to gange pr. aften 1.–24. december kl. 16–20. Ønsker du kun manuel start, så sæt chancen til 0 % under **Tidspunkter og hyppighed** og lad morgenrutinen stå tom.

| Jeg vil gerne … | Åbn | Vælg |
| --- | --- | --- |
| Kun have besøg under en bestemt aftale | Kalender | Kalender og aftalens fulde titel |
| Prøve en Nest Mini | Højttaler og leg | Kun når jeg selv starter, højttaler og taletjeneste, fx Google AI TTS |
| Skifte stemme i Google AI TTS | Højttaler og leg | Nissens stemme |
| Lade nissen vælge en leg | Højttaler og leg | Overrask mig |
| Starte når vi står op | Morgenrutine | En udløser og en leg. Husk at tillade tale om morgenen, hvis legen kræver det |
| Holde lyset tændt | Lysløjer | Vælg kun Tæl nissens hop og en tændt dæmpbar lampe |

**Nissens navn** bruges i de indbyggede hilsner, lydprøven, legene, invitationen til Nissefest og i historien i stedet for Fnuller. I egne tekster kan du skrive `Hej fra {navn}!` for at indsætte navnet. I YAML hedder feltet `nissenavn`. Et tomt felt bevarer de oprindelige replikker.

**Tale er slået fra som standard.** Prøv lyden selv først. Som standard bruger nissen højst 15 % og skruer kun ned. Slå **Fast lydstyrke ved tale og musik** til under **Flere indstillinger**, hvis et lavt musikniveau gør stemmen svær at høre. En Cast-højttaler kan også afspille en forbindelseslyd.

### WLED i lyslegene

**Lysløjer → Brug WLED-effekter** er slået til fra start. Vælg strippen i den almindelige liste over lamper. Nissen finder selv lys fra [Home Assistants WLED-integration](https://www.home-assistant.io/integrations/wled/) og tjekker deres `effect_list`. Hvis du har opdelt strippen, så vælg de segmenter, der skal være med. Hovedlyset styrer kun strøm og lysstyrke.

En egnet WLED-strip deltager også, når nissen vælger en anden lampe. Ved Små fodspor indgår strippen i ruten på højst fem lamper. Reglerne er de samme for automatisk og manuel start.

| Leg | Hvad sker der på strippen? |
| --- | --- |
| Nisseblink | Et kort glimt af julelys med Fairy |
| Små fodspor | Et lysspor med Meteor Smooth |
| Nissen gaber | Breathe følger ændringerne i lysstyrke |
| Julemagi | Fairy med skift mellem rød og grøn grundfarve |
| Tæl nissens hop | En fast farve med 1–3 tydelige hop i lysstyrken |
| Nissedans | Lysbølger i begge retninger med Running Dual |
| Farvejagten | Fire rolige ændringer i lysstyrken i den farve, nissen siger |
| Nissen nyser | Et rødt lys, der lyser op og falder til ro |
| Trylleordet | Rødt lys vokser i fire trin efter trykket på trylleknappen |
| Nissefest | Fairy, Aurora, Colorwaves og Colortwinkles i cirka fem sekunder hver |

Nissen vælger de [WLED-effekter](https://kno.wled.ge/features/effects/), som findes på den enkelte strip. Mangler en effekt, prøver nissen et alternativ eller behandler lampen som en almindelig lampe. I farveopgaverne og tællelegen bruges Solid med bløde skift i lysstyrken, så en regnbue ikke afslører flere farver eller forstyrrer tællingen. Nissen vælger ingen stroboskopeffekter. Den aktuelle palet, hastighed og intensitet på din WLED påvirker udseendet. Prøv først selv.

Tænd strippen for at bruge alle legene. Nisseblink, Små fodspor og Nissefest kan også vække en slukket strip, medmindre **Dril kun med tændte lamper** er slået til. Nissen læser først den tidligere effekt og styrke. Lad legen køre færdig, så den kan gendanne lyset. Nissen ændrer ikke indstillingen for Live override. En aktiv videostream til WLED kan derfor skjule effekterne.

### Adaptive Lighting

**Flere indstillinger → Genoptag Adaptive Lighting** er slået til som standard. Nissen finder selv aktive profiler og springer lamper over, som allerede er markeret som manuelt styret. Slukkede profiler forbliver slukkede.

Nissen gemmer kun scener for de lamper, der deltager. Hvis Home Assistant kan opdele en lysgruppe i de enkelte lamper, får hver lampe sin egen gendannelse. Det gælder også, når kun nogle af gruppens lamper var tændt.

Lamper, der var slukket ved start, får en direkte slukkommando. Nissen gentager den inden frigivelsen til Adaptive Lighting, selv hvis Home Assistant allerede viser lampen som slukket. Vil du helt undgå at tænde slukkede lamper, kan du slå **Lysløjer → Dril kun med tændte lamper** til.

For tændte lamper kontrollerer nissen også lysstyrke, farve og effekt, når lampen oplyser dem. Efter eventuelle nye forsøg frigiver nissen de nye manuelle markeringer. I de næste cirka fem sekunder retter den kun tænd/sluk, så Adaptive Lighting kan justere lysstyrke og farve. Vent med at ændre de berørte lamper, til runden er slut.

Kan Home Assistant stadig ikke bekræfte en lampe, viser **Notifikationer → Nisseløjer · Tjek lyset** tidspunkt, entitets-id og forventet og meldt tænd/sluk-tilstand. Beskeden forsvinder efter næste vellykkede runde. Et manuelt stop eller en genstart kan afbryde gendannelsen.

Hvis en lampe hænger i manuel styring fra en tidligere version, så sluk og tænd den én gang i Home Assistant. Under **Udviklerværktøjer → Tilstande** kan du se, om lampen stadig står i `manual_control` på profilens hovedkontakt.

### Vælg nissens stemme

Under **Højttaler og leg** hedder det tidligere felt **Stemme** nu **Taletjeneste**. Dit valg af TTS-enhed bliver stående ved opdatering.

Med **Google AI TTS** kan du vælge mellem 30 stemmer i **Nissens stemme**. Prøv fx Achird (venlig), Sulafat (varm) eller Puck (munter). Gem automationen og tryk på **Lydprøve** for at sammenligne stemmer med den samme sætning. Stemmen gælder alle nissens replikker, også historien og invitationen til Nissefest. Melodierne er uændrede.

**Standard** beholder tjenestens stemme. Andre taletjenester bruger altid deres egen stemme. Ved en valgt Google AI-stemme bruger nissen `da-DK`, hvis sprogkoden står på `da`. Har du ladet feltet stå tomt, bruger tjenesten sit standardsprog.

### Prøv stemmen uden at tænde lys

1. Tillad manuel tale under **Højttaler og leg**. Vælg **Lydprøve – kun tale** som handling for startknappen og **Kør handlinger**.
2. Slå **Fast lydstyrke ved tale og musik** til under **Flere indstillinger**. Hvis 20 % er for lavt, så prøv 25–30 %. Uden fast lydstyrke kan nissen kun skrue ned.
3. Gem og brug startknappen, mens højttaleren er ledig. Lyt fra de pladser, hvor børnene sidder. Øg med 5 procentpoint ad gangen, indtil ordene er tydelige. Prøv først uden børnene.
4. Vælg den normale leg igen og gem. Har du valgt en separat rullemenu, kan du tilføje og vælge **Lydprøve** i den i stedet.

Prøven bruger samme sætning, stemme og indstilling for lydstyrke ved hver afspilning. Den ændrer hverken lys eller historiens bogmærke. Under **Flere indstillinger → Lydstyrke til tale og musik** kan du vælge 1–100 % i trin på ét procentpoint. Standardværdien er 15 %. Hvis du tidligere skrev en værdi over 50 % direkte i YAML, så tjek den før næste afspilning. Den gamle grænse på 50 % gælder ikke længere.

**Nest Mini og andre Cast-højttalere i standby** kan stå som `off` uden at vise lydstyrken. Når nissen skal tale, forsøger den at vække en Cast-højttaler i denne tilstand og venter op til 10 sekunder på lydstyrken. Der kan komme en forbindelseslyd, før nissen indstiller lydstyrken. En optaget eller lydløs højttaler og en højttaler på 0 % får fortsat fred.

Hvis lydprøven når frem til højttalerkontrollen og bliver blokeret, kan du se hvorfor i **Notifikationer** i Home Assistant. Prøv igen, når højttaleren er ledig og har lyd på. Den næste lydprøve fjerner den gamle besked.

### Genbrug af tale

Nissen beder Home Assistant om at gemme tale lokalt med `cache: true`. Det er også Home Assistants normale standard. Når samme replik med samme taletjeneste, sprog og stemme allerede er gemt, afspiller Home Assistant den igen uden at bede taletjenesten om ny lyd. Nye replikker, en ændret stemme eller en tømt cache kan kræve ny tale. Der bliver kun dannet tale, når en replik skal bruges.

### Fjollelyde

Tryk på **Fjollelyde** for et tilfældigt klip. Hold knappen inde for altid at få “Vær stille, vær stille, min røv skal spille!” efterfulgt af en [kæmpeprut](Audio/Fjollelyde/Kaempeprut.mp3). De øvrige klip er [numsetrompeten](Audio/Fjollelyde/Numsetrompet.mp3), [hoppehuen](Audio/Fjollelyde/Hoppehue.mp3) og [kælketuren](Audio/Fjollelyde/Kaelk.mp3).

Som standard bruger nissen din valgte stemme til de fire replikker. Lydeffekten følger efter talen. Hvis taletjenesten mangler, er utilgængelig eller højttaleren ikke bekræfter talen inden for 15 sekunder, prøver nissen et færdigt klip med en fast dansk, syntetisk nissestemme (eSpeak NG) og lydeffekt. Højttaleren skal kunne hente MP3-filer fra GitHub.

**Flere indstillinger → Brug den valgte taletjeneste til Fjollelyde** er slået til som standard fra v1.15.3. Har du gemt indstillingen som slået fra, beholder du de færdige klip uden forbrug af talekvote. Begge muligheder kræver en højttaler og tilladelse til manuel tale. Knapper, lydstyrke og kalenderbetingelser er uændrede.

### Nissefest

Tryk på **Nissefest** på det opdaterede dashboard, eller vælg legen som handling for din startknap under **Højttaler og leg**. Tillad manuel tale og vælg højttaler og taletjeneste. Festen starter kun manuelt. Den indgår hverken i **Overrask mig**, de tilfældige besøg eller morgenrutinen.

Nissen inviterer til dans og venter, til højttaleren er færdig med at tale. Med **Julemix** spiller den én instrumental julemelodi pr. fest. De tre klip varer hver 20 sekunder ved 96 slag i minuttet.

1. [Jingle Bells](Audio/Jingle-Bells.mp3) med celesta og bjælder
2. [Søren Banjomus](Audio/Soeren-Banjomus.mp3) med banjo og klarinet over melodien *Skidamarink*
3. [Deck the Halls](Audio/Deck-the-Halls.mp3) med fløjte, marimba og strygere

Har du allerede valgt et **Bogmærke** under **Dagens nissehistorie**, bruger Julemix det til at huske rækkefølgen. Efter tredje melodi starter rækken forfra. Nissen husker kun melodien, når højttaleren melder, at musikken er startet. Historien bliver på samme afsnit. Uden bogmærke vælger nissen tilfældigt, så en melodi kan gentages.

Under **Flere indstillinger → Musik til Nissefest** kan du beholde Julemix, vælge en fast melodi (også [Nissevrik](Audio/Nissevrik.mp3)) eller vælge **Ingen musik**. Ved opdatering giver den gamle standardadresse til Nissevrik også Julemix. Højttaleren henter de indbyggede klip direkte fra GitHub. Du kan også angive din egen MP3-adresse, fx `media-source://media_source/local/Nissevrik.mp3` for en fil i roden af Home Assistants lokale mediemappe. Vælg et klip på 20 sekunder.

Højttaleren bruger samme lydstyrke til musik og tale. Lyset starter, når højttaleren melder afspilning, og skifter hold hvert andet slag. Hvis højttaleren ikke bekræfter musikken inden for seks sekunder, danser lyset alligevel, og Home Assistant viser en notifikation. Uden bekræftet afspilning af selve invitationen starter festen ikke.

WLED-strips med en passende effekt følger musikken med et effektskift for hvert ottende slag. De øvrige lamper fordeles tilfældigt på op til fire hold. Farvepærer skifter mellem fem farver, dæmpbare lamper pulserer mellem 20 og 65 %, og rene tænd/sluk-lamper blinker på skift. Festen varer cirka 20 sekunder plus den tid, lamperne bruger på at svare. Både tændte og slukkede lamper deltager, medmindre du har valgt **Dril kun med tændte lamper**. Nissen respekterer også indstillingen for Adaptive Lighting. Lad festen køre færdig, så nissen kan gendanne lyset.

### Nissens dashboard

#### Automatiske besøg

[Hent historikkortet](Dashboard/nissens_besoeg.yaml) til **Tilføj kort → Manuelt**. Vælg en teksthjælper som **Dagens nissehistorie → Bogmærke** i automationen, og ret `input_text.nissebog` i kortet til den samme hjælper. Brug minimum 0 og maksimum 100 tegn. Har du allerede et bogmærke, kan du fortsætte med det.

Kortet viser de seneste fem automatiske besøg med lokal dato, tid og aktivitet, nyeste først. Morgenrutinen er markeret med *Morgen*. Flere lysløjer i samme besøg giver én linje. En lysløje registreres efter første gennemførte lampesekvens, og en morgenleg med tale registreres, når højttaleren melder afspilning. Tidspunktet er besøgets start. Manuelle starter, lydprøver og afviste kalenderforsøg tæller ikke. Listen starter med første automatiske besøg efter opdateringen.

#### Manuel betjening

[Kopiér kortet med otte knapper](Dashboard/nissens_dashboard.yaml) · [Åbn som rå YAML](https://raw.githubusercontent.com/mrmultifunk/home-assistant-blueprints/main/Dashboard/nissens_dashboard.yaml)

Kortet bruger Home Assistants indbyggede knapper og kræver ingen hjælpere.

1. Find automationens entitets-id under **Udviklerværktøjer → Tilstande**.
2. Vælg **Tilføj kort → Manuelt** på dashboardet. Indsæt kortet og erstat `automation.nisse` på linjen med `&nisse` med dit eget id. Lad `&nisse` og `*nisse` stå, så alle otte knapper bruger samme automation.
3. Gem og tryk på **Lysløjer**. Kortet viser, om automationen er tilgængelig, om den kører, og hvornår den sidst startede. Hvis du skifter id senere, kan Home Assistant have skrevet det ud ved hver knap. Ret i så fald alle forekomster.

**Hvis der ikke sker noget**, så tjek først, om tidspunktet for seneste start ændrer sig. Hvis det står stille, så tjek id, ekstra betingelser og om en leg allerede er i gang. Hvis det ændrer sig, så åbn automationens seneste sporing. Kalenderen, lampens egenskaber og højttalerens tilstand kan stoppe legen efter start. En start er ingen garanti for, at hele legen blev gennemført.

**Lysløjer** på dashboardet er altid lydløs. Både ikonet og selve knappen starter kun lyset, også når tale er tilladt. Din almindelige startknap og automatiske besøg følger fortsat dit talevalg. **Overrask mig**, **Nissens morgenmad**, **Farvejagten**, **Nissedans**, **Nissen nyser**, **Nissefest** og **Fjollelyde** kræver, at manuel tale er tilladt. Knapperne følger kalenderen og ekstra betingelser og virker kun, når automationen er slået til. De vælger legen direkte uden at ændre din morgenrutine.

<details>
<summary>Alle ni lege, bogmærket og trylleordet</summary>

Under **Højttaler og leg** kan du vælge, hvad din egen startknap og **Kør handlinger** starter. Skattejagt, sok og trylleord kræver forberedelse og kan kun vælges ved manuel start. Udfyld felterne under **Skattejagt, sok og trylleord**. Brug **Dagens nissehistorie** til bogmærket.

| Leg | Hvad sker der? | Hvad skal være klar? |
| --- | --- | --- |
| Nissens morgenmad | Nissen stiller et fjollet spørgsmål om mad. | Højttaler og tale |
| Farvejagten | Nissen siger en farve. Lampen viser den i 20 sekunder, mens børnene finder noget i samme farve. | En tændt farvepære |
| Nissedans | Nissen inviterer til pingvindans, mens lampen skifter roligt i styrke. | En tændt dæmpbar lampe |
| Nissen nyser | Nissen fortæller om en fjer og siger et lille atju. Lampen bliver rød i fem sekunder. | En tændt farvepære |
| Nissefest | Efter en invitation danser lyset i cirka 20 sekunder. | Mindst én tilgængelig lampe, en højttaler og manuel start |
| Skattejagt | Nissen læser dit eget spor op. | Gem skatten og udfyld sporet. Kun manuel start |
| Den forsvundne sok | Nissen beder om hjælp til at finde sin sok. | Gem sokken og udfyld sporet. Kun manuel start |
| Dagens nissehistorie | Fnuller finder en lille lyd i sin vante. Historien har 14 afsnit. | En teksthjælper til bogmærket |
| Trylleordet | Børnene siger remsen. På dit signal bliver lampen rød i ti sekunder. | En tændt farvepære og en knap. Kun manuel start |

**Overrask mig** vælger mellem morgenmad, farvejagt, dans og nys ud fra de tændte lamper. Alle lege kræver tale. De bruger kun de lamper, du har valgt. Vælg gerne enkelte lamper med bløde overgange. Nissen stiller lyset tilbage efter legen.

**Trylleordet**

Efter oplæsningen har du 60 sekunder til at trykke på startknappen igen eller på en særskilt hemmelig knap, hvis du har valgt sådan en. Vent til børnene har sagt *Risengrød og pebernød, gør nu lampen julerød!* Intet tryk betyder ingen farveændring. Automationen bruger ingen mikrofon eller talegenkendelse.

**Bogmærket**

Opret en tom teksthjælper under **Indstillinger → Enheder og tjenester → Hjælpere**, og vælg den under **Dagens nissehistorie**. Den skal have plads til mindst 16 tegn. Et afsnit gemmes, når højttaleren har meldt afspilning og derefter er ledig igen. Gentagelser samme dag giver samme afsnit. Efter en pause fortsætter historien med ét nyt afsnit, uanset hvor lang pausen var.

Hvis du har valgt et kalenderfilter, gælder det altid for historien, også ved manuel start. Lad sidste afsnit stå for at høre det igen, eller tøm hjælperen for at begynde forfra. Du kan erstatte historien med din egen, ét kort afsnit pr. linje.

Julemix tilføjer `~1`, `~2` eller `~3` til bogmærket. Hvert automatisk besøg gemmes efter et `#`. Med minimum 0 og maksimum på mindst 80 tegn er der plads til fem besøg, også når du bruger historien og Julemix. Kortere hjælpere gemmer kun de besøg, der er plads til. Tømmer du hjælperen, slettes besøgene, og historien og melodierne starter forfra.

</details>

<details>
<summary>Kalender, lyde og lysløjer</summary>

**Kalender**

Vælg en kalender og skriv hele titlen på en begivenhed, fx `Familieweekend`.
Nissen kommer kun, mens aftalen er i gang. Nissen ignorerer store og små
bogstaver samt mellemrum i starten og slutningen. Alle overlappende aftaler
tjekkes, inklusive heldagsaftaler og flerdagesaftaler. En aftale, der slutter
fredag kl. 15, tillader ikke et besøg kl. 15 eller senere.

- Lad begge felter stå tomme for at slå filteret fra. En ufuldstændig opsætning eller en utilgængelig kalender blokerer besøget.
- Kalenderen skal understøtte `calendar.get_events`. Filteret tjekkes ved starten af besøget, også ved **Kør handlinger**.
- Du kan undtage startknappen og **Kør handlinger**. Historien, morgenrutinen og tilfældige besøg følger stadig kalenderen.
- En aftale starter ikke i sig selv et besøg. Tidsplanen og eventuelle andre betingelser gælder fortsat.

**Tæl nissens hop**

Vælg en tændt, dæmpbar lampe og kun **Tæl nissens hop**. Lampen ændrer
lysstyrke og vender tilbage 1–3 gange uden at slukke. Lamper med understøttelse
af overgange giver bløde skift. Lad børnene trykke på knappen og tælle med.

**Tale**

Under **Flere indstillinger** vælger du **Lydstyrke til tale og musik** og **Fast lydstyrke ved tale og musik**.
Lad først en voksen afprøve niveauet i rummet. Brug fx 20 % som udgangspunkt, og justér efter behov.

| Lydstyrke sat til 20 % | Højttaler før tale | Under tale | Efter tale |
| --- | --- | --- | --- |
| Fast lydstyrke slået fra | 5 % | 5 % | 5 % |
| Fast lydstyrke slået til | 5 % | 20 % | 5 % |
| Begge indstillinger | 60 % | 20 % | 60 % |

Højttaleren skal være ledig. Nissen respekterer lydløs, 0 %, ukendt lydstyrke og pauset musik.
Hvis højttaleren ikke bekræfter et passende niveau inden for fem sekunder, springes talen over.
Efter bekræftet afspilning og afslutning gendannes det tidligere niveau, hvis højttaleren stadig
står på det niveau, nissen valgte. Ved manglende status eller afbrydelse kan lydstyrken blive stående
på taleniveauet. En fast indstilling på højttaleren kan stadig opleves forskelligt fra stemme til stemme.

Her er et eksempel til Google AI TTS under `use_blueprint.input`. Brug `da` i stedet for `da-DK` til Google Translate.

```yaml
stemme: tts.google_ai_tts
stemmevalg: achird
sprog: da-DK
fast_lydstyrke: true
lydloft: 20
```

Du kan også ændre nissens egne hilsner under **Flere indstillinger**. Skriv én hilsen pr. linje.

**Hvor mange løjer pr. besøg?**

| Indstilling | Startknap, morgenrutine og Kør handlinger | Tilfældigt besøg |
| --- | --- | --- |
| Alle ved manuel start og morgenrutine (standard) | Alle valgte | Én tilfældig |
| Alle valgte løjer ved hvert besøg | Alle valgte | Alle valgte |
| Én tilfældig løje ved hvert besøg | Én tilfældig | Én tilfældig |

Nissen går gennem **Nisseblink → Små fodspor → Nissen gaber → Julemagi → Tæl nissens hop**
med to sekunders pause mellem løjerne. Fravalgte løjer og løjer, som
lamperne ikke understøtter, springes over. Lyset gendannes undervejs.

For at se alle fem kan du fx vælge to tændte lamper, hvoraf mindst én
er en dæmpbar farvepære. Har du kun almindelige tænd/sluk-lamper, får
du Nisseblink og Små fodspor.

</details>

<details>
<summary>Egne startknapper og rullemenu</summary>

Bruger du allerede knaphjælpere, kan du beholde dem. De findes nu under **Flere indstillinger → Egne startknapper**. Din startknap springer tidsrum, lodtrækning og minimumspause over. Et nyt tryk under et besøg ignoreres, bortset fra signalet i Trylleordet.

**Valgfri menu på dashboardet**

Opret en hjælper af typen Rullemenu med disse valg, eller kun dem, du vil bruge. Vælg den i blueprintet under **Flere indstillinger → Egen rullemenu**. Tilføj menuen og din startknap til dashboardet. Et menuskift alene starter ingen leg.

```text
Lysløjer
Overrask mig
Nissens morgenmad
Farvejagten
Nissedans
Nissen nyser
Nissefest
Skattejagt
Den forsvundne sok
Dagens nissehistorie
Trylleordet
```

Her er et kort til dashboardet. Tilpas entitetsnavnene til dine hjælpere.

```yaml
type: entities
title: Nissens værksted
show_header_toggle: false
entities:
  - entity: input_select.nisseleg
    name: Vælg en leg
    icon: mdi:teddy-bear
  - entity: input_button.vaek_nissen
    name: Væk nissen
    icon: mdi:gesture-tap-button
```

Menuen styrer kun den manuelle start. Uden en menu bruger nissen det faste valg i automationen. Hvis en leg ikke går i gang, kan du tjekke automationens spor, kalenderfilteret, tilladelsen til tale og om højttaleren er ledig.

</details>

## Version history

See [CHANGELOG.md](CHANGELOG.md).
