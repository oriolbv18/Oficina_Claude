# Guió de planificació: l'equip d'agents i l'oficina

> **Per a qui és aquest document:** per al xat de Claude Code que s'obri a la carpeta `Oficina_Claude` de l'ordinador de l'usuari. Llegeix-lo sencer abans de començar.
>
> **Objectiu:** crear un equip d'agents i skills **globals** (a `~/.claude`), perquè funcionin a **tots** els xats de Claude Code de l'ordinador, i al final una oficina 3D que mostri en directe qui treballa.
>
> **Regla d'or:** un pas cada vegada. A cada punt ✋ cal ensenyar el resultat i **esperar el vistiplau** de l'usuari abans de continuar.

---

## 0. Context ràpid

| | |
|---|---|
| **Usuari** | Estudiant de 1r d'Enginyeria de Sistemes Aeroespacials i de Telecomunicacions (UPC, Castelldefels). Assignatures: Càlcul, Àlgebra i Geometria, Física, Electrònica, Química i Empresa (inclou Transport Aeri). Finals al gener. |
| **Ordinador** | ASUS VivoBook, i5-1135G7, Iris Xe, 8 GB de RAM soldada i quasi sempre plena. **Cal gastar poca memòria.** Probablement Windows: comprova-ho al pas 0. |
| **Idioma** | Català sempre. Al xat, fórmules en Unicode (vₒ, r², √, ∫, ≤, →), **mai LaTeX ni etiquetes HTML**. LaTeX només dins dels HTML. |
| **Model** | Tots els agents amb **Opus** i esforç alt: es busca el millor resultat. Es controla el consum sense perdre qualitat (vegeu la secció 4). |
| **Què ja existeix al PC** | La skill `penjar-html` (penja HTML al visor de la tablet; cal indicar sempre la carpeta de l'assignatura), la secció de graphify al `~/.claude/CLAUDE.md`, moltes skills de disseny (algunes repetides) i les notes de memòria a `~/.claude/projects/*/memory/`. **No s'ha de refer ni esborrar res d'això.** |
| **No es vol** | Una skill d'estil MentA, ni un agent per assignatura. |

### L'equip

| Tipus | Nom | Fitxer | Què fa |
|---|---|---|---|
| Agent | **Nai** | `agents/nai.md` | Apunts de qualsevol assignatura a partir de PDF, fotos, diapositives i temari |
| Agent | **Gabriel Osorio** | `agents/gabriel-osorio.md` | Webs i apps (pensades per a iPad i iPhone) |
| Agent | **Carol G** | `agents/carol-g.md` | Correctora: revisa amb ulls nous la feina de Nai i de Gabriel, i els exercicis de l'usuari amb els criteris del professor |
| Skill | Disseny d'apunts | `skills/disseny-apunts/` | Plantilla fixa: teoria interactiva + esquema A4 horitzontal |
| Skill | Disseny d'apps | `skills/disseny-apps/` | Normes de disseny d'apps per a iOS |
| Skill | Profe | `skills/profe/` | Explicacions pas a pas, com a classe |
| Skill | Examen | `skills/examen/` | Simulacres, targetes i qüestionaris amb l'estructura real de l'examen |
| Skill | Treballs | `skills/treballs/` | Documents i Excel amb l'estil de l'usuari |

---

## 1. Arquitectura: com funciona a tots els xats

```
Oficina_Claude/              ← aquest repo (font de veritat, amb historial a GitHub)
├─ CLAUDE.md                 ← instruccions d'aquest projecte
├─ PLA-OFICINA.md            ← aquest guió
├─ equip/
│  ├─ CLAUDE.global.md       ← bloc que s'afegeix al ~/.claude/CLAUDE.md
│  ├─ agents/                nai.md · gabriel-osorio.md · carol-g.md
│  └─ skills/                disseny-apunts/ · disseny-apps/ · profe/ · examen/ · treballs/
├─ install.ps1               ← copia equip/ a ~/.claude (amb còpia de seguretat)
├─ oficina/                  ← pas 9
└─ backups/                  ← còpies de ~/.claude (fora de git: posa-ho al .gitignore)
```

**Per què funciona a tots els xats:** Claude Code carrega sempre `~/.claude/CLAUDE.md`, `~/.claude/agents/` i `~/.claude/skills/`, sigui quina sigui la carpeta on s'obre el xat. Per tant, n'hi ha prou d'instal·lar-ho allà.

**Flux de treball fix:**
1. S'edita a `equip/` (mai directament a `~/.claude`).
2. S'executa `install.ps1`, que fa:
   - una còpia de seguretat de `~/.claude/{CLAUDE.md,agents,skills}` a `backups/AAAA-MM-DD_hhmm/`;
   - la còpia dels fitxers nous; si un fitxer ja existeix i és diferent, **ensenya la diferència i pregunta** abans de sobreescriure'l;
   - al `CLAUDE.md` global, només afegeix o actualitza el bloc que hi ha entre `<!-- EQUIP:INICI -->` i `<!-- EQUIP:FI -->`, **sense tocar la resta** (graphify).
3. Commit al repo.

Fes servir còpia i no enllaços simbòlics: a Windows els enllaços necessiten permisos especials.

---

## 2. Què s'ha après dels apunts actuals (referència d'estil)

L'usuari té els apunts com a **artefactes de claude.ai**. Aquest resum s'ha fet llegint-los (desembre de 2026), perquè des del PC potser no s'hi pot accedir. Si en aquest xat hi ha l'eina `claude-artifacts`, es poden tornar a obrir.

| Artefacte | Assignatura | Què té de bo |
|---|---|---|
| **Exponencial: derivar i integrar** | Càlcul | Full d'estudi serè: font Literata, fons blanc, carmí per a regles i avisos i blau per als exemples. Requadre de «regles d'or» a dalt i gràfica SVG de eˣ amb tangents al costat. Taules «funció → exponent → derivada → resultat». Diagrama de flux «Quin mètode faig servir?» amb passos numerats. Seccions «Errors típics» i «Practica». **Té CSS d'impressió A4 complet.** |
| **Àlgebra i Geometria – Quan et demanin… (Temes 3 i 4)** | Àlgebra | Claude Doc amb una taula de tres columnes: **«Quan et demanin…» → «Fes…» → «Ex.»** (codi de l'exercici on es va fer). Una secció «Per revisar als teus exercicis» amb els errors concrets de l'usuari i el resultat correcte. Fórmules en Unicode. **És el format més útil per a l'esquema imprimible.** |
| **Teoria Control 2** | Física | Targetes que giren en 3D, amb «La sé / No la sé», progrés guardat a `localStorage`, filtre per tema amb xips de colors, «Només les que no sé», «Barreja» i dreceres de teclat. Qüestionari d'una pregunta cada vegada amb opcions barrejades, explicació en cada resposta, resultat per tema i «Torna a fer les fallades». Fons de paper mil·limetrat. Fonts Space Grotesk, Inter i IBM Plex Mono. |
| **Repàs Control 2** | Física | Estructura del control amb punts per apartat, «Constants i unitats», requadres de fórmula, caixes de «trampa», «Errors que penalitzen» i checklist «Abans d'entregar». |
| **Simulacions Control 2** | Física | «Quina nota necessites», normes de correcció del professor, simulacres amb la solució plegada i la frase «Les solucions s'han comprovat numèricament». |
| **Apunts de Transport Aeri** | Empresa | El més vistós: tema visual tret de la matèria (panell de sortides d'aeroport, senyals de taxiway, avió que avança per la «pista» en fer scroll). Filtres de fórmules per categoria amb exemple desplegable, **calculadores amb sliders**, gràfics SVG interactius (donut de costos), exercicis com a «portes d'embarcament» i test. |
| **Camp elèctric en 3D** | Física | Escena **Three.js** amb OrbitControls al costat d'un panell de teoria, etiquetes de colors per a cada vector (E, d, p, n, dS) i pestanyes agrupades per problema d'examen. |
| **Òrbita, nova pell** | App pròpia | Maquetes d'iPad (1180 px) i d'iPhone (390 px) amb «què hi guanyes / què hi perds» i esforç de cada proposta. Estètica fosca d'espai, fonts Unbounded i Instrument Sans, un color per assignatura. **És la referència per a Gabriel.** |

### Patrons comuns que la plantilla ha de conservar

- `viewport-fit=cover` i marges amb `env(safe-area-inset-*)`, perquè es llegeixen a l'iPad.
- Variables CSS per a tots els colors, **tema clar/fosc** amb `prefers-color-scheme` i un botó que posa `data-theme`.
- Un trio de fonts: titular amb caràcter, cos llegible i monoespai per a etiquetes («eyebrow» en majúscules petites).
- **Un color per tema o bloc**, que es repeteix a xips, punts, vores i etiquetes.
- Requadres semàntics: regla o fórmula clau, exemple treballat, compte/trampa, error típic.
- Exemples treballats amb **passos numerats**, solucions desplegables i comprovació final (✓).
- Fórmules amb **MathJax 3 (SVG)**: és el que fan servir tots els apunts actuals. Vegeu la decisió D2.
- Progrés a `localStorage` amb una clau pròpia per a cada document.
- `prefers-reduced-motion` respectat.

---

## 3. Pas a pas

### Pas 0 · Preparació (sense crear res a `~/.claude`)

1. Comprova el sistema operatiu, la versió de Claude Code (`claude --version`) i on és `~/.claude`. A Windows és `C:\Users\<usuari>\.claude`.
2. **Còpia de seguretat** de `~/.claude/CLAUDE.md`, `agents/`, `skills/` i `settings.json` a `backups/`. Afegeix `backups/` al `.gitignore`.
3. Fes un **inventari** i ensenya'l en una taula:
   - les skills instal·lades, marcant les que semblin repetides **sense esborrar-ne cap**;
   - els agents que ja hi hagi;
   - què conté el `CLAUDE.md` global (la secció de graphify s'ha de conservar);
   - els hooks de `settings.json`;
   - els plugins i servidors MCP actius.
4. Consulta la documentació oficial de Claude Code per confirmar el format actual de:
   - la capçalera dels agents (`name`, `description`, `tools`, `model`, `effort`);
   - les skills (`SKILL.md` amb `name` i `description`, i fitxers de suport);
   - els esdeveniments de hooks (`PreToolUse`, `SubagentStart`, `SubagentStop`, `Stop`…).
   **No et refiïs de la memòria:** aquests formats canvien.

✋ Ensenya l'inventari.

### Pas 1 · Entendre l'usuari

1. Llegeix totes les notes de `~/.claude/projects/*/memory/`.
2. Busca la carpeta d'apunts de l'ordinador (hi hauria d'haver subcarpetes per assignatura, com `Àlgebra i Geometria/` i `Càlcul/`) i llegeix els HTML de mostra, si hi són: `EDO - Teoria.html` i `Calcul_C2_Teoria.html`.
3. Combina-ho amb la secció 2 d'aquest document.
4. Escriu un **resum del que has entès**: estil d'explicació, estil visual, assignatures, professors i criteris coneguts, i errors habituals de l'usuari.

✋ L'usuari ha de confirmar que és correcte.

### Pas 2 · Instruccions globals (`equip/CLAUDE.global.md`)

Proposta de bloc. Ajusta-la amb el que hagis après al pas 1:

```markdown
<!-- EQUIP:INICI -->
## Com treballar amb mi
- Respon en català, clar i sense tecnicismes innecessaris. El primer cop que surti un terme tècnic, posa'l en català i, entre parèntesis, en anglès.
- Fórmules al xat en text Unicode llegible (vₒ, r², √, ∫). Mai LaTeX ni etiquetes HTML al xat. LaTeX només dins dels HTML.
- Si et dic «pista», dona'm només el primer pas.

## El meu equip (agents a ~/.claude/agents)
- Apunts → **Nai**. Webs i apps → **Gabriel Osorio**. Revisió important → **Carol G** (només si ho demano o si és una entrega important: gasta més).
- Un sol agent alhora, mai en paral·lel, si no ho demano.
- Encàrrecs concrets: quin tema, quines pàgines, quin fitxer.
- Skills: profe (explicar), examen (preparar exàmens), treballs (documents i Excel), disseny-apunts, disseny-apps.

## Normes
- No publiquis, no esborris i no instal·lis res sense preguntar-m'ho.
- Per penjar HTML a la tablet, fes servir penjar-html i indica sempre la carpeta de l'assignatura.
<!-- EQUIP:FI -->
```

Crea `install.ps1` en aquest pas (només per al `CLAUDE.md`) i prova'l.

✋ Ensenya el `CLAUDE.md` global abans i després.

### Pas 3 · Skills **Profe** i **Examen** (prioritat: finals al gener)

**`profe/SKILL.md`**: s'activa quan l'usuari pregunta com es fa un exercici o no entén un concepte.
1. Intuïció en una o dues frases, amb una analogia o un exemple físic.
2. Formalisme.
3. Resolució pas a pas, **molt a poc a poc, com es fa a classe**. Explica d'on surt cada número, defineix cada variable i diu quin teorema o quina propietat s'aplica a cada pas.
4. Comprovació: unitats, ordre de magnitud, un cas límit o substitució.
5. Errors típics d'aquest tipus d'exercici.
6. Un exercici semblant perquè el faci l'usuari, **sense la solució** fins que la demani.
7. Si no està clar com ho fa el professor, cal dir-ho: cada assignatura de la UPC té la seva notació i els seus criteris.
8. Si detecta que a l'usuari li falta base de Batxillerat, ho diu i ho repassen primer.
9. Al xat, fórmules en Unicode.

**`examen/SKILL.md`**
- Abans de començar, demana l'**estructura real** de l'examen: apartats, punts, temes, normes de correcció i quina nota necessita (com a *Repàs Control 2* i *Simulacions Control 2*). Pot demanar un examen antic, però **només per copiar-ne l'estructura**.
- Exercicis **originals**, mai copiats de controls anteriors, amb la solució pas a pas plegada.
- Totes les solucions **comprovades numèricament amb Python** abans d'entregar-les.
- Formats possibles:
  - simulacre amb rellotge;
  - targetes que giren amb progrés;
  - qüestionari amb explicació, resultat per tema i «Torna a fer les fallades».

  Per a aquests dos últims, fes servir el patró de *Teoria Control 2*.
- La sortida HTML segueix la skill `disseny-apunts`.

**Prova:** una explicació d'un exercici de Càlcul i un mini simulacre de 3 exercicis.

✋ L'usuari aprova el to i l'estructura.

### Pas 4 · **Nai** + skill **disseny-apunts**

**`skills/disseny-apunts/`**
```
SKILL.md                 ← normes i com fer servir la plantilla
plantilla-teoria.html    ← esquelet complet amb tot el CSS i JS (només s'hi omple el contingut)
plantilla-esquema.html   ← esquelet A4 horitzontal
components.md            ← fragments HTML de cada component, per copiar
```
**Per què la plantilla és un fitxer:** Nai la copia i només hi escriu el contingut. Així no ha de regenerar 300 línies de CSS cada vegada (**estalvi de tokens**) i tots els apunts queden iguals.

**HTML 1: teoria interactiva**
- **Índex lateral** fix en pantalla ample (iPad horitzontal i PC). Al mòbil es converteix en una fila de xips a dalt.
- Capçalera amb una línia petita a sobre (assignatura · tema · data), títol, entradeta i xips de temes de colors.
- Components:
  - requadre de **regles d'or**;
  - targetes de concepte;
  - **exemple treballat** amb passos numerats i comprovació ✓;
  - requadre **Compte!** amb els errors típics;
  - taula **«Quan et demanin… → Fes…»**;
  - **solucions desplegables** (`<details>`).
- **Gràfics interactius**: SVG o canvas amb sliders. Three.js només si el 3D ajuda de debò, com a *Camp elèctric en 3D*.
- **Caselles «Ja ho entenc»** a cada secció, amb progrés a `localStorage` i una barra de progrés.
- Opcional: targetes i qüestionari al final, amb el patró de *Teoria Control 2*.
- **Tema clar/fosc**, àrees segures, `prefers-reduced-motion`, i CSS d'impressió decent.

**HTML 2: esquema imprimible**
- `@page { size: A4 landscape; margin: 8mm }`, 3 o 4 columnes, lletra d'unes 9 pt, **d'1 a 3 pàgines**.
- Dens: fórmules, conceptes, la taula «Quan et demanin… → Fes…» i els errors típics. Res interactiu.
- `print-color-adjust: exact` i `break-inside: avoid` a cada bloc.
- S'ha de veure bé amb Ctrl+P, **sense botó d'imprimir**.

**`agents/nai.md`**
- Capçalera: `model: opus`, `effort: high`, `tools: Read, Write, Edit, Glob, Grep, Bash`.
- Descripció (perquè la triï automàticament): «Fa apunts de qualsevol assignatura a partir de PDF, fotos, diapositives o temari».
- Instruccions:
  1. Abans de començar, confirma l'encàrrec: assignatura, tema, pàgines i fitxers d'origen.
  2. Llegeix **només** el material indicat.
  3. Segueix la skill `disseny-apunts`: copia la plantilla i omple-la.
  4. **No t'inventis teoria.** Si una cosa no és al material o en dubtes, marca-la amb un avís visible (⚠ «Per confirmar amb el professor»).
  5. **Abans d'entregar:**
     - refés **tots** els càlculs i exemples amb Python;
     - compara la teoria amb el material original;
     - fes una captura de les dues pàgines amb el navegador sense finestra (Edge a Windows: `msedge --headless --screenshot` i `--print-to-pdf`) i comprova que l'esquema faci entre 1 i 3 pàgines.
  6. Desa els fitxers a la carpeta de l'assignatura: `<Tema> - Teoria.html` i `<Tema> - Esquema.html`.
  7. Al final, **pregunta** si cal penjar-ho amb `penjar-html` (carpeta = assignatura).

**Prova:** un tema real que triï l'usuari.

✋ L'usuari revisa el disseny i el rigor.

### Pas 5 · Skill **Treballs**

- Català impersonal («s'ha vist», «s'observa»), prosa sòbria, **sense llistes amb negretes ni fletxes**.
- Excel:
  - referències directes a cel·les amb un sol `$` davant de la columna (`=$B10*$B5`);
  - **sense noms definits** i **sense números escrits dins de les fórmules** (cada dada a la seva cel·la);
  - comprovar el fitxer obrint-lo amb `openpyxl` i recalculant.
- Comprova si cal instal·lar alguna dependència (`python-docx`, `openpyxl`) i **pregunta abans** d'instal·lar-la.

**Prova:** un paràgraf i un Excel petits.

✋

### Pas 6 · **Gabriel Osorio** + skill **disseny-apps**

**`skills/disseny-apps/SKILL.md`** reuneix en una sola skill les normes que ja hi ha repartides entre les skills de disseny instal·lades. **No en dupliquis ni n'esborris cap:** extreu-ne només el que cal.
- Pensada per a **iPad i iPhone**: `viewport-fit=cover`, àrees segures a tots quatre costats, objectius tàctils de 44 pt com a mínim i `100dvh` (no `100vh`).
- **Navegació amb el gest d'iOS, sense botons de tornar.** Cada pantalla s'ha de poder tancar lliscant.
- Res de disseny bàsic o «potxo»:
  - jerarquia tipogràfica clara;
  - un sistema de colors amb variables;
  - animacions amb molla, curtes i que es puguin interrompre;
  - estats buits, de càrrega i d'error dissenyats.
- Referència d'estil: *Òrbita, nova pell* (vegeu la secció 2).
- Abans de fer cap canvi gran, ensenya **maquetes d'iPad i d'iPhone** amb «què hi guanyes / què hi perds».

**`agents/gabriel-osorio.md`**
- Capçalera: `model: opus`, `effort: high`, `tools: Read, Write, Edit, Glob, Grep, Bash`.
- Instruccions:
  1. **Pregunta abans de prendre decisions importants**: arquitectura, llibreries, canvis grans de disseny.
  2. **No publica ni esborra res sense preguntar.**
  3. Abans d'entregar, **executa l'app** i comprova que funciona: servidor local, captura a mida d'iPhone (390 px) i d'iPad (1180 px), i cap error a la consola.

**Prova:** una app petita que triï l'usuari.

✋

### Pas 7 · **Carol G** (correctora)

- Capçalera: `model: opus`, `effort: high`, `tools: Read, Glob, Grep, Bash`. **Sense Write ni Edit:** informa dels errors però no els arregla. Així continua mirant la feina amb ulls nous.
- Bash només per refer càlculs i executar proves, **mai per modificar fitxers**.
- Revisa:
  - els càlculs;
  - la coherència entre la teoria i el material original;
  - la notació i els criteris del professor;
  - en les apps, que funcionin i que s'hi pugui navegar bé.
- Retorna una taula: gravetat (🔴 greu, 🟠 a revisar, 🟢 detall), on és l'error, què hi diu, què hauria de dir i per què.
- Només s'activa quan l'usuari ho demana o en entregues importants.

**Prova:** revisar els apunts del pas 4.

✋

### Pas 8 · Revisar el consum

- Fes una llista amb l'usuari dels **connectors i plugins** que no fa servir (Shopify, Vercel, Canva, Supabase…) per desactivar-los. **Ell decideix.**
- Comprova que cada agent només tingui les eines que necessita.

✋

### Pas 9 · Oficina 3D

**Abans de començar, pregunta a l'usuari com vol que es vegi l'oficina.**

Proposta tècnica, pensada per a 8 GB de RAM:
- Una sola pàgina HTML amb **Three.js** que s'obre amb doble clic, **sense servidor**. Una planta, estil low-poly **original** fet amb geometries simples o models de llicència lliure. Sense Synty ni Blender.
- Personatges: **Nai**, **Gabriel Osorio** i **Carol G**. Les skills poden ser objectes de la taula: la pissarra és Profe, el rellotge és Examen, la llibreta és Treballs.
- **Estat en directe amb hooks** (no gasten tokens) a `~/.claude/settings.json`:
  - quan comença un subagent (o un `PreToolUse` de l'eina d'agents, que porta el `subagent_type`), el personatge comença a treballar i apareix en què;
  - quan s'activa una skill (`PreToolUse` de l'eina `Skill`), s'encén l'objecte corresponent;
  - quan acaba (`SubagentStop` o `Stop`), el personatge torna a estar lliure.

  Els hooks escriuen `oficina/estat.js` (`window.ESTAT = {...}`). La pàgina torna a carregar aquest script cada 2 s. Així funciona amb `file://` sense servidor.
- Poc consum:
  - **només es redibuixa quan canvia l'estat** o quan es mou la càmera (no a cada fotograma);
  - es limita a 30 fps;
  - no hi ha ombres dinàmiques;
  - `devicePixelRatio` com a màxim 1,5;
  - s'atura amb `visibilitychange` quan la pestanya està amagada.

✋

---

## 4. Com gastar menys sense perdre qualitat

1. **Un agent alhora.** Res en paral·lel si no ho demana l'usuari.
2. **Encàrrecs concrets.** Tema, pàgines, fitxer. Res de «fes els apunts de Càlcul».
3. **Plantilles en fitxers.** No es regenera el disseny cada vegada.
4. **Eines mínimes** a cada agent.
5. **Descripcions de skill curtes i precises**, perquè només es carreguin quan calen.
6. **Carol G només quan cal.**
7. Els subagents comencen sense context: cal passar-los l'encàrrec complet en el primer missatge, perquè no hagin de tornar a buscar-ho.

---

## 5. Decisions pendents (cal preguntar-les a l'usuari quan arribi el moment)

| # | Pregunta | Recomanació |
|---|---|---|
| D1 | **Plantilla fixa o un tema visual per assignatura?** El pla demana una plantilla única, però els apunts que més agraden (Transport Aeri) tenen un tema visual propi. | L'estructura i els components, fixos. Per a cada assignatura només canvien la paleta i un detall de la capçalera. |
| D2 | **MathJax o KaTeX?** El pla deia KaTeX, però tots els apunts actuals fan servir MathJax 3. | MathJax: ja està provat amb el visor de la tablet. KaTeX és més ràpid, però caldria tornar-ho a provar tot. |
| D3 | **Han de funcionar sense internet?** Les fonts i MathJax es carreguen des d'internet. | Si el visor de la tablet sempre té connexió, deixar-ho com ara. Si no, incloure-ho dins del fitxer (fa l'HTML més gran). |
| D4 | **Pujar també les skills a claude.ai?** Així Profe, Examen i Treballs també funcionarien als xats normals i a l'iPad. | Sí, al final, si l'usuari ho vol. |
| D5 | **Aspecte de l'oficina** | Només al pas 9. |
