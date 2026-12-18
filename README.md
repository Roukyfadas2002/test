Reproduis l’échantillon visuel GestionEquipeCRA, dashboard de scrum master en français. Tu livres uniquement cet échantillon statique, ouvrable en double-cliquant un fichier HTML. Tu n’inventes aucune page, aucune personne, aucune donnée, aucun composant, aucun texte.

# 1. Socle

- HTML, CSS et JavaScript natif.
- Zéro build, zéro framework, zéro React, zéro bundler, zéro npm, zéro serveur, zéro runtime.
- Les pages se lisent en file://. Ne lance pas un serveur pour les écrire ni pour les vérifier.
- Tous les scripts sont classiques, sans type="module", sans import, sans export. Un module ne se charge pas en file://.
- JavaScript autorisé : fonctions, classes, custom elements, sessionStorage, history.replaceState, URLSearchParams, matchMedia, requestAnimationFrame, Web Animations API (element.animate), IntersectionObserver, canvas 2d, optional chaining, CSS.escape.
- Interdit : fetch pour le contenu, async/await inutile, localStorage, cookies, service worker, view transitions, librairie d’animation, spinner, squelette, barre de progression animée autre que les trois jauges statiques.
- Aucun style en ligne pour une couleur. La seule exception est style="--p: NN%" sur les trois <i> des jauges (custom property de largeur, pas une couleur).
- Pas de thème jeu, pas d’illustration de pièce, pas de marron, pas de second accent.
- Interface en français. html lang="fr".
- Personnes autorisées, et aucune autre : Équipe IS, Léa, Inès, Marc.
- Date figée de la démo : vendredi 11 décembre 2026. N’utilise pas la date du système.
- Chaque page a un seul h1.
- Une seule mise en avant à la fois : une carte miel, ou la première story, ou la première personne, ou le premier rituel. Le reste est verre, brume ou lin.

Ne génère pas : package.json, README, AGENTS.md, tests, dossier .agents, dossier vendor, page de démo d’orbe, image de fond. Le fond est du CSS. Le fichier sample/assets/reference-aura.jpg n’est pas référencé par le HTML.

# 2. Arborescence

sample/index.html
sample/pages/tableau.html
sample/pages/sprint.html
sample/pages/equipe.html
sample/pages/rituels.html
sample/css/tokens.css
sample/css/base.css
sample/css/components.css
sample/css/motion.css
sample/js/config.js
sample/js/boot.js
sample/js/storage.js
sample/js/chrome.js
sample/js/nav.js
sample/js/load.js
sample/js/shell.js
sample/js/orbs.js

index.html est la seule entrée. Il ne contient pas le dashboard.

sample/index.html, exact :

<!DOCTYPE html>
<html lang="fr">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta name="theme-color" content="#0a0e1a" />
    <meta http-equiv="refresh" content="0; url=pages/tableau.html" />
    <title>Échantillon · Tableau</title>
    <script>
      location.replace("pages/tableau.html");
    </script>
  </head>
  <body>
    <p><a href="pages/tableau.html">Ouvrir le tableau</a></p>
  </body>
</html>

# 3. En-tête et scripts de chaque page

Identique sur les quatre pages, seuls le <title>, aria-current, l’orbe, la légende du voile et .sheet-body changent.

Head, dans cet ordre :

<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<meta name="theme-color" content="#0a0e1a" />
<title>Échantillon · {Tableau|Sprint|Équipe|Rituels}</title>
<link rel="stylesheet" href="../css/tokens.css" />
<link rel="stylesheet" href="../css/base.css" />
<link rel="stylesheet" href="../css/components.css" />
<link rel="stylesheet" href="../css/motion.css" />
<script src="../js/config.js"></script>
<script src="../js/boot.js"></script>

Fin de body, dans cet ordre, après le shell :

<script src="../js/orbs.js"></script>
<script src="../js/storage.js"></script>
<script src="../js/chrome.js"></script>
<script src="../js/nav.js"></script>
<script src="../js/load.js"></script>
<script src="../js/shell.js"></script>

boot.js est dans le head pour que html.is-loading existe avant le premier paint. Le voile est donc visible dès la première image. Les autres scripts sont en bas, après le DOM.

# 4. Squelette commun

<body>
  <div class="room" aria-hidden="true"></div>
  <div class="shell">
    <nav class="rail pane" aria-label="Raccourcis">
      <span class="mark" aria-hidden="true"></span>
      <!-- 4 liens icône -->
    </nav>
    <div class="stage">
      <header class="top">
        <span></span>
        <nav class="nav pane" aria-label="Principal">
          <span class="mark" aria-hidden="true"></span>
          <!-- 4 liens texte -->
        </nav>
        <div class="tools">
          <button type="button" data-reload>Recharger</button>
          <span class="avatar" aria-hidden="true">IS</span>
        </div>
      </header>
      <div class="sheet" data-load aria-busy="true">
        <div class="veil" role="status">
          <thinking-orb state="…" size="64" theme="dark"></thinking-orb>
          <p>…</p>
        </div>
        <div class="sheet-body" inert>
          …contenu de la page…
        </div>
      </div>
    </div>
  </div>
</body>

Le <span> vide dans .top est un équilibreur de grille. Il n’a pas de classe. Il reste vide. En largeur étroite il est masqué avec .nav.

La page courante porte aria-current="page" sur son lien du rail ET sur son lien de .nav. Les trois autres liens n’ont pas aria-current. Le rail utilise aria-label égal au libellé et ne met pas le texte visible. La nav du haut met le texte visible et n’a pas d’aria-label sur les liens.

Liens du rail, SVG viewBox="0 0 24 24" aria-hidden="true". Le style de trait est dans le CSS global des svg, pas sur l’élément.

1. href="tableau.html" aria-label="Tableau"
   <path d="M4 10.5 12 4l8 6.5V20a1 1 0 0 1-1 1h-5v-6H10v6H5a1 1 0 0 1-1-1z"/>
2. href="sprint.html" aria-label="Sprint"
   <path d="M4 7h16M4 12h10M4 17h7"/>
3. href="equipe.html" aria-label="Équipe"
   <circle cx="9" cy="8" r="3"/>
   <path d="M3.5 19a5.5 5.5 0 0 1 11 0M17 11a2.5 2.5 0 1 0-2-4"/>
   <path d="M17 19a4.5 4.5 0 0 0-2.2-3.8"/>
4. href="rituels.html" aria-label="Rituels"
   <rect x="4" y="5" width="16" height="15" rx="2"/>
   <path d="M8 3v4M16 3v4M4 10h16"/>

Liens de .nav, texte seul : Tableau, Sprint, Équipe, Rituels. Mêmes href.

chrome.js réécrit ces deux barres depuis Sample.navItems au chargement. Le HTML initial doit déjà être correct, identique à config.js, pour le premier paint avant le script.

# 5. Contenu, page par page

## Tableau

title : Échantillon · Tableau
orbe : state="searching" size="64" theme="dark"
légende : Lecture du tableau
h1.sr-only : Tableau
Pas de section.pane.page. Le contenu est une div.grid de cinq sections.pane.

section.profile.pane aria-labelledby="profile-title"
  h2#profile-title Équipe
  div.who
    span.avatar aria-hidden="true" : IS
    div
      strong : Équipe IS
      p.role : Scrum master
  div.split
    div.mini : strong Créneaux / span Vendredi
    div.mini : strong Rituels / span 3 aujourd'hui

section.work.pane aria-labelledby="work-title"
  h2#work-title Travaux en cours
  div.cards
    article.card.honey
      span Sprint 14
      strong Saisie des temps
      p 68 % · objectif du sprint
      div.bar aria-hidden="true" > i style="--p: 68%"
    article.card.mist
      span Vendredi
      strong Revue
      p 40 % · démonstration
      div.bar aria-hidden="true" > i style="--p: 40%"
    article.card.blush
      span Cet après-midi
      strong Affinage
      p 55 % · prochain sprint
      div.bar aria-hidden="true" > i style="--p: 55%"

section.detail.pane aria-labelledby="detail-title"
  h2#detail-title Sprint
  div.rows
    div.row : span Nom / b Sprint 14
    div.row : span Équipe / b : texte « 4 personnes » puis span.pill En cours
    div.row : span Objectif / b Fiabiliser la saisie
    div.row : span Revue / b Vendredi 11
    div.row : span Blocages / b 3 ouverts

section.calendar.pane aria-labelledby="cal-title"
  h2#cal-title : texte « Décembre » puis span.sr-only « 2026 »
  div.cal role="grid" aria-labelledby="cal-title"
  Sept en-têtes role="columnheader" :
    lu title="lundi"
    ma title="mardi"
    me title="mercredi"
    je title="jeudi"
    ve title="vendredi"
    sa title="samedi"
    di title="dimanche"
  Le 1er décembre 2026 est un mardi. Une cellule vide d’abord :
    span role="gridcell" sans classe, sans texte
  Puis les jours. Classe day, role="gridcell", aria-label="N décembre", texte = N, sauf :
    11 : classe today (pas day), aria-current="date", aria-label="11 décembre, aujourd'hui"
    12 : classe soon (pas day), aria-label="12 décembre"
  Jours présents : 1 à 31. Aucun jour de janvier. Aucun bouton. Le calendrier n’est pas interactif.

section.inbox.pane aria-labelledby="inbox-title"
  h2#inbox-title Messages
  article.note
    span.avatar aria-hidden="true" LD
    div : strong Léa / p La saisie bloque encore sur les demi-journées.
  article.note
    span.avatar.mist aria-hidden="true" IN
    div : strong Inès / p La démo de vendredi est prête à être montrée.
  article.note
    span.avatar.blush aria-hidden="true" MA
    div : strong Marc / p Deux histoires à affiner avant 14 h.

Aires, dans cet ordre du DOM : profile, work, detail, calendar, inbox.

## Sprint

title : Échantillon · Sprint
orbe : state="weaving" size="64" theme="dark"
légende : Assemblage du sprint
.sheet-body contient une seule section.pane.page aria-labelledby="sprint-title"
  h1#sprint-title Sprint 14
  p.role Fiabiliser la saisie des temps · revue vendredi
  div.list
    article.story.featured
      div : strong Saisie des demi-journées / span Léa · bloquée
      b 8 points
    article.story
      div : strong Export mensuel / span Inès · en cours
      b 5 points
    article.story
      div : strong Rappel du vendredi / span Marc · en revue
      b 3 points
    article.story
      div : strong Objectif affiché / span prête
      b 2 points
Une seule story.featured. Pas d’avatar dans les stories.

## Équipe

title : Échantillon · Équipe
orbe : state="listening" size="64" theme="dark"
légende : Écoute de l'équipe
Apostrophe typographique droite ASCII dans « l'équipe » : caractère '.
section.pane.page aria-labelledby="team-title"
  h1#team-title Équipe IS
  p.role Quatre personnes · sprint 14
  div.people
    article.person.featured
      span.avatar aria-hidden="true" IS
      div : strong Facilitation / span Scrum master
    article.person
      span.avatar aria-hidden="true" LD
      div : strong Léa / span Saisie des temps
    article.person
      span.avatar.mist aria-hidden="true" IN
      div : strong Inès / span Revue
    article.person
      span.avatar.blush aria-hidden="true" MA
      div : strong Marc / span Affinage

## Rituels

title : Échantillon · Rituels
orbe : state="composing" size="64" theme="dark"
légende : Préparation des rituels
section.pane.page aria-labelledby="rite-title"
  h1#rite-title Cette semaine
  p.role Vendredi 11 décembre · un rituel mis en avant
  div.events
    article.event.featured
      span.avatar aria-hidden="true" 09
      div : strong Daily / span Aujourd'hui · 09:30
    article.event
      span.avatar.mist aria-hidden="true" 11
      div : strong Revue / span Aujourd'hui · 11:00
    article.event
      span.avatar.blush aria-hidden="true" 12
      div : strong Rétrospective / span Aujourd'hui · 11:30
    article.event
      span.avatar aria-hidden="true" 14
      div : strong Affinage / span Aujourd'hui · 14:00

Heures sur 24 h avec deux chiffres et deux-points. L’avatar du rituel mis en avant affiche 09, pas une initiale.

# 6. config.js

Script classique, pas une IIFE. Il crée le namespace et rien d’autre.

window.Sample = window.Sample || {};
Sample.pages = ["tableau.html", "sprint.html", "equipe.html", "rituels.html"];
Sample.entry = "tableau.html";
Sample.demoDate = { year: 2026, month: 12, day: 11, label: "Vendredi 11 décembre" };
Sample.navItems = quatre objets { href, label, icon } dont icon est la chaîne SVG intérieure exacte de la section 4 (path/circle/rect, pas la balise svg).
Sample.easeSoft = "cubic-bezier(0.22, 0.08, 0.2, 1)";
Sample.timings = {
  repeatWindow: 4000,
  waitFull: 900,
  waitShort: 420,
  revealFull: 520,
  revealShort: 340,
  leave: 300,
  leaveRepeat: 180,
  failsafe: 2200,
  markMs: 360,
  markQuickMs: 220,
  pulseMs: 300,
  iconMs: 200,
  iconQuickMs: 160
};
Sample.handoff = { glided: false, repeat: false, from: null };

Commentaire obligatoire en tête de tokens.css, et ces nombres doivent rester égaux des deux côtés :

waitFull 900 + revealFull 520, donc failsafe ≥ 2200
waitShort 420 + revealShort 340
leave 300 / leaveRepeat 180
mark 360 / markQuick 220
pulse 300
paneEnter 320, qui est --dur-pane
repeatWindow 4000
easeSoft identique à --ease-soft

paneEnter et iconMs vivent en CSS (--dur-pane 320ms, --dur-icon 200ms). iconQuickMs n’existe qu’en JS.

# 7. tokens.css — valeurs exactes

Fichier unique :root. Pas de couche, pas de préfixe.

Commentaire d’en-tête : le budget motion ci-dessus.

--cream: #f6f1e8
--muted: color-mix(in srgb, var(--cream) 94%, transparent)
--ink: #10233f
--ink-soft: color-mix(in srgb, var(--ink) 78%, transparent)
--accent: #0e4c8a
--accent-top: #1b63aa
--focus: #f6d7a8
--honey: #f3e4cc
--mist: #d3e4f3
--blush: #efe4d8
--night: #0a0e1a
--glass: color-mix(in srgb, #0c1428 72%, transparent)
--rim: color-mix(in srgb, white 38%, transparent)
--glow-warm: rgba(232, 96, 64, 0.58)
--glow-warm-soft: rgba(255, 168, 108, 0.28)
--glow-cool: rgba(72, 104, 196, 0.7)
--glow-cool-deep: rgba(36, 56, 130, 0.55)
--sand-hi: #fff6ea
--sand-lo: #ead7ba
--rail-fill-top: #152038
--rail-fill-mid: #0e1628
--rail-fill-bot: #0a101c
--veil-scrim: color-mix(in srgb, #080c16 62%, transparent)

--space-1: 8px
--space-2: 12px
--space-3: 16px
--space-4: 24px
--shell-pad: 18px
--rail-col: 72px
--shell-gap: var(--space-3)
--pane-pad: 16px 18px
--top-h: 50px
--stage-gap: var(--space-2)
--veil-top: calc(var(--shell-pad) + var(--top-h) + var(--stage-gap))
--veil-left: calc(var(--shell-pad) + var(--rail-col) + var(--shell-gap))
--rail-narrow-pad: 8px
--rail-narrow-link: 52px
--rail-narrow-height: calc(var(--rail-narrow-pad) + var(--rail-narrow-link) + var(--rail-narrow-pad))

--dur-micro: 100ms
--dur-mark: 360ms
--dur-mark-quick: 220ms
--dur-pulse: 300ms
--dur-pane: 320ms
--dur-icon: 200ms

--sheen: linear-gradient(180deg,
  color-mix(in srgb, white 10%, transparent),
  color-mix(in srgb, white 4%, transparent))

--shade:
  inset 0 1px 0 color-mix(in srgb, white 22%, transparent),
  0 1px 1px color-mix(in srgb, #02050c 30%, transparent),
  0 18px 40px color-mix(in srgb, #02050c 36%, transparent),
  0 40px 80px color-mix(in srgb, #02050c 22%, transparent)

--lift:
  inset 0 1px 0 #fff,
  inset 0 0 0 1px color-mix(in srgb, var(--accent) 42%, white),
  0 12px 26px color-mix(in srgb, var(--accent) 14%, transparent)

--ease-soft: cubic-bezier(0.22, 0.08, 0.2, 1)
--ease-out: cubic-bezier(0.16, 1, 0.3, 1)
--ease-enter: var(--ease-soft)
--ease-exit: var(--ease-soft)
--spring-fallback: cubic-bezier(0.22, 1.2, 0.36, 1)

--spring: linear(
  0,
  0.016 0.5%,
  0.06 1%,
  0.226 2%,
  1.116 5.4%,
  1.375 6.6%,
  1.527 7.7%,
  1.565 8.2%,
  1.585 8.8%,
  1.581 9.3%,
  1.559 9.8%,
  1.458 10.9%,
  0.937 14.3%,
  0.784 15.5%,
  0.693 16.6%,
  0.67 17.1%,
  0.657 17.7%,
  0.671 18.7%,
  0.729 19.8%,
  1.042 23.3%,
  1.13 24.5%,
  1.182 25.6%,
  1.201 26.7%,
  1.192 27.7%,
  1.156 28.8%,
  0.977 32.2%,
  0.925 33.4%,
  0.894 34.5%,
  0.882 35.6%,
  0.887 36.6%,
  0.907 37.7%,
  1.045 42.4%,
  1.069 44.5%,
  1.059 46.3%,
  0.979 50.9%,
  0.96 53.4%,
  0.966 55.3%,
  1.013 59.9%,
  1.024 62.3%,
  0.986 71.2%,
  1.008 79.9%,
  0.995 88.9%,
  1
)

Puis, toujours sur :root :
color-scheme: dark;
font: 15px/1.45 "Avenir Next", "Segoe UI", ui-sans-serif, system-ui, sans-serif;
color: var(--cream);

Le ressort --spring sert uniquement à l’élastique de fin de scroll. La pastille, le masque, le flou et la pulsation utilisent --ease-soft, qui ne dépasse pas.

# 8. base.css

* { box-sizing: border-box; }
html { background: var(--night); }
body {
  margin: 0;
  min-height: 100vh;
  min-height: 100dvh;
  overscroll-behavior: contain;
}

.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
}

.room est le fond Aura, fixed, inset 0, overflow hidden, pointer-events implicites (les pseudo sont pointer-events: none).
background-color: var(--night);
background-image, dans cet ordre de peinture (le premier est au-dessus) :
  radial-gradient(ellipse 58% 64% at 70% 44%, var(--glow-warm), transparent 64%)
  radial-gradient(ellipse 42% 52% at 78% 62%, var(--glow-warm-soft), transparent 68%)
  radial-gradient(ellipse 50% 78% at 16% 36%, var(--glow-cool), transparent 62%)
  radial-gradient(ellipse 40% 52% at 8% 72%, var(--glow-cool-deep), transparent 70%)
  radial-gradient(ellipse 90% 55% at 50% 115%, rgba(4, 8, 18, 0.92), transparent 52%)
  linear-gradient(165deg, #141a2e 0%, #0c1220 42%, #070b14 100%)

.room::before et ::after : content "", position absolute, inset -8%, pointer-events none.
::before :
  radial-gradient(ellipse 48% 42% at 66% 40%, rgba(255, 120, 84, 0.34), transparent 70%),
  radial-gradient(ellipse 36% 48% at 20% 46%, rgba(96, 132, 230, 0.32), transparent 68%)
  filter: blur(42px)
::after :
  inset: 0 (écrase le -8%)
  opacity: 0.7
  mix-blend-mode: multiply
  repeating-linear-gradient(90deg,
    transparent 0,
    transparent 3px,
    rgba(6, 10, 22, 0.55) 3px,
    rgba(6, 10, 22, 0.55) 4px)
Ce sont des cannelures verticales d’1 px tous les 4 px. Pas d’image, pas de bruit SVG.

.shell {
  position: relative;
  z-index: 1;
  display: grid;
  grid-template-columns: var(--rail-col) minmax(0, 1fr);
  gap: var(--shell-gap);
  min-height: 100vh;
  min-height: 100dvh;
  padding: var(--shell-pad);
  max-width: 1680px;
  margin-inline: auto;
}
.stage { display: flex; flex-direction: column; gap: var(--stage-gap); min-width: 0; }

Verre, .pane:not(.rail) :
  background:
    linear-gradient(180deg, color-mix(in srgb, white 8%, transparent), transparent 42%),
    var(--glass);
  border: 1px solid color-mix(in srgb, white 14%, transparent);
  border-radius: 28px;
  box-shadow: var(--shade);
@supports (backdrop-filter: blur(20px)) {
  .pane:not(.rail) {
    background:
      linear-gradient(180deg, color-mix(in srgb, white 7%, transparent), transparent 40%),
      color-mix(in srgb, #0a1224 42%, transparent);
    -webkit-backdrop-filter: blur(20px) saturate(1.35);
    backdrop-filter: blur(20px) saturate(1.35);
  }
}
Sans backdrop-filter, le premier fond --glass reste. Pas de verre dans un verre : cartes, rangées, minis, stories, avatars et pastille intérieure sont opaques ou en sheen, jamais en backdrop-filter.

.page { padding: var(--pane-pad); }

.rail, exclu du verre :
  position: sticky;
  top: var(--shell-pad);
  z-index: 40;
  isolation: isolate;
  display: flex;
  flex-direction: column;
  align-items: center;
  align-self: start;
  gap: var(--space-1);
  height: fit-content;
  padding: 14px 0;
  background: linear-gradient(180deg, var(--rail-fill-top), var(--rail-fill-mid) 58%, var(--rail-fill-bot));
  border: 1px solid color-mix(in srgb, white 14%, transparent);
  border-radius: 28px;
  box-shadow: var(--shade);
  touch-action: manipulation;
Aucun backdrop-filter. Aucun scale. Aucune transition de transform sur .rail lui-même. Le flou d’une barre fixe avale les touches : c’est pour cela qu’elle reste opaque.

.top {
  position: relative;
  z-index: 40;
  display: grid;
  grid-template-columns: 1fr auto 1fr;
  align-items: center;
  gap: var(--space-2);
}
.nav {
  position: relative;
  display: flex;
  gap: 4px;
  justify-self: center;
  padding: 6px;
  border-radius: 999px;
}
.rail a, .nav a, .tools button {
  position: relative;
  z-index: 1;
  display: grid;
  place-items: center;
  width: 42px;
  height: 42px;
  border: 0;
  border-radius: 14px;
  background: transparent;
  color: inherit;
  font: inherit;
  text-decoration: none;
  touch-action: manipulation;
  cursor: pointer;
}
.nav a {
  width: auto;
  height: 38px;
  padding: 0 16px;
  border-radius: 999px;
  font-size: 14px;
}
Hover de .rail a, .nav a, .tools button :
  background: color-mix(in srgb, white 10%, transparent);
  box-shadow: inset 0 0 0 1px color-mix(in srgb, var(--rim) 55%, transparent);
Active :
  background: color-mix(in srgb, white 6%, transparent);
  box-shadow: inset 0 1px 2px color-mix(in srgb, #02050c 35%, transparent);

Fond statique de l’entrée courante, avant que JS pose html.nav-ready, partagé par .mark, .rail a[aria-current="page"] et .nav a[aria-current="page"] :
  background: linear-gradient(180deg,
    color-mix(in srgb, white 18%, transparent),
    color-mix(in srgb, white 8%, transparent));
  box-shadow:
    inset 0 1px 0 color-mix(in srgb, white 42%, transparent),
    inset 0 0 0 1px color-mix(in srgb, var(--accent) 70%, white);

.mark {
  position: absolute;
  left: 0;
  top: 0;
  z-index: 0;
  pointer-events: none;
  border-radius: 14px;
  transform-origin: center;
  scale: 0;
}
.nav .mark { border-radius: 999px; }

html.nav-ready .rail a[aria-current="page"],
html.nav-ready .nav a[aria-current="page"],
et leur :hover :
  background: transparent;
  box-shadow: none;
Dès que la pastille est posée, le lien courant ne porte plus son propre fond. Seul .mark dessine la pastille. La pastille n’est pas un enfant du lien : c’est un frère absolu, dimensionné en JS (width/height inline) et déplacé uniquement par transform.

Focus visible, .rail a, .nav a, .tools button :
  outline: 2px solid var(--focus);
  outline-offset: 2px;
Jamais d’outline bleu. Le doré --focus reste lisible sur le bleu nuit et sur l’accent.

.tools { display: flex; align-items: center; gap: var(--space-1); justify-self: end; }
.tools button[data-reload] {
  width: auto;
  padding: 0 16px;
  border-radius: 999px;
  background: linear-gradient(180deg,
    color-mix(in srgb, white 16%, transparent),
    color-mix(in srgb, white 8%, transparent));
  box-shadow:
    inset 0 1px 0 color-mix(in srgb, white 22%, transparent),
    inset 0 0 0 1px color-mix(in srgb, var(--accent) 38%, transparent);
}
.tools .avatar {
  opacity: 0.72;
  box-shadow: inset 0 1px 0 color-mix(in srgb, white 55%, transparent);
}

svg {
  width: 18px;
  height: 18px;
  fill: none;
  stroke: currentColor;
  stroke-width: 1.7;
  stroke-linecap: round;
  stroke-linejoin: round;
  pointer-events: none;
}
Le clic tombe sur le <a>, jamais sur le SVG.

@media (min-width: 1681px) {
  .shell { gap: var(--space-4); }
  .stage { gap: var(--space-3); }
}

@media (max-width: 980px) {
  .shell {
    grid-template-columns: 1fr;
    padding-top: calc(var(--rail-narrow-height) + 20px + env(safe-area-inset-top, 0px));
    max-width: none;
  }
  .rail {
    position: fixed;
    top: env(safe-area-inset-top, 0px);
    left: calc(var(--shell-pad) + env(safe-area-inset-left, 0px));
    right: calc(var(--shell-pad) + env(safe-area-inset-right, 0px));
    flex-direction: row;
    gap: var(--space-1);
    padding: var(--rail-narrow-pad);
    border-radius: 0 0 26px 26px;
  }
  .rail a { flex: 1; width: auto; height: var(--rail-narrow-link); }
  .nav, .top > span { display: none; }
  .top { grid-template-columns: 1fr auto; }
}
À 980 px et moins, chaque icône occupe une part égale. La barre reste opaque, fixed, au-dessus du contenu. Le header ne montre plus que Recharger et l’avatar, alignés à droite.

@media (forced-colors: active) {
  .pane, .rail, .card, .row, .mini, .story, .person, .event {
    background: Canvas;
    color: CanvasText;
    border: 1px solid CanvasText;
  }
  .mark { display: none; }
  .rail a[aria-current="page"],
  .nav a[aria-current="page"],
  .cal .today {
    outline: 2px solid Highlight;
    outline-offset: -2px;
  }
}

Pile visuelle : .room au fond, .shell à z-index 1, voile à z-index 30, .rail et .top à z-index 40. Le voile ne passe jamais au-dessus de la barre.

# 9. components.css

h1, h2 { margin: 0; font-weight: 620; letter-spacing: -0.03em; }
h1 { font-size: clamp(1.25rem, 1.1rem + 0.6vw, 1.5rem); }
h2 { font-size: 1rem; }
.profile h2, .work h2 { font-size: 1.125rem; }
.role { margin: 2px 0 0; color: var(--muted); font-size: 13px; }

.avatar {
  width: 42px;
  height: 42px;
  border-radius: 50%;
  display: grid;
  place-items: center;
  flex: none;
  background: linear-gradient(180deg, #fff8ee, var(--honey));
  color: var(--ink);
  font-weight: 700;
  box-shadow:
    inset 0 1px 0 color-mix(in srgb, white 80%, transparent),
    0 8px 16px color-mix(in srgb, #061426 20%, transparent);
}
.avatar.mist { background: linear-gradient(180deg, #f4f9fc, var(--mist)); }
.avatar.blush { background: linear-gradient(180deg, #faf6f1, var(--blush)); }
Texte d’avatar toujours en encre, sauf l’avatar d’un bloc .featured (règle plus bas).

.pill {
  flex: none;
  border-radius: 999px;
  padding: 4px 8px;
  background: color-mix(in srgb, white 14%, transparent);
  color: var(--cream);
  font-size: 12px;
  font-style: normal;
  box-shadow: inset 0 0 0 1px color-mix(in srgb, white 18%, transparent);
}

.grid {
  display: grid;
  grid-template-columns: minmax(0, 0.9fr) minmax(0, 1.1fr) minmax(0, 1.1fr);
  grid-template-areas:
    "profile work work"
    "detail calendar inbox";
  gap: var(--space-2);
}
.profile { grid-area: profile; }
.work { grid-area: work; }
.detail { grid-area: detail; }
.calendar { grid-area: calendar; }
.inbox { grid-area: inbox; }
Ces cinq, plus, ont padding: var(--pane-pad).

.work a en plus :
  border-color: color-mix(in srgb, white 20%, transparent);
  box-shadow:
    var(--shade),
    inset 0 1px 0 color-mix(in srgb, white 16%, transparent);

.who { display: flex; gap: var(--space-2); align-items: center; margin: var(--space-3) 0; }
.who .avatar { width: 72px; height: 72px; font-size: 22px; }
.split { display: flex; gap: var(--space-1); margin-top: var(--space-3); }
.mini {
  flex: 1;
  min-width: 0;
  padding: 10px 12px;
  border-radius: 16px;
  background: linear-gradient(180deg,
    color-mix(in srgb, white 12%, transparent),
    color-mix(in srgb, white 6%, transparent));
  border: 1px solid color-mix(in srgb, white 14%, transparent);
  box-shadow: inset 0 1px 0 color-mix(in srgb, white 16%, transparent);
}
.mini strong, .row b { display: block; font-size: 13px; min-width: 0; }
.mini span, .row > span, .note p { color: var(--muted); font-size: 12px; }

.cards {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: var(--space-2);
  margin-top: var(--space-2);
}
.card {
  display: flex;
  flex-direction: column;
  gap: 4px;
  min-height: 0;
  padding: var(--space-2);
  border-radius: 18px;
  color: var(--ink);
}
.card p, .card span { color: var(--ink-soft); font-size: 12px; }
.card p { margin: 6px 0 0; }
.card.honey {
  background: linear-gradient(180deg, var(--sand-hi), var(--honey) 58%, var(--sand-lo));
  box-shadow: var(--lift);
}
.card.mist {
  background: linear-gradient(180deg,
    color-mix(in srgb, #f4f9fc 88%, white),
    color-mix(in srgb, var(--mist) 82%, white));
  box-shadow: inset 0 1px 0 color-mix(in srgb, white 70%, transparent);
}
.card.blush {
  background: linear-gradient(180deg,
    color-mix(in srgb, #faf6f1 90%, white),
    color-mix(in srgb, var(--blush) 85%, white));
  box-shadow: inset 0 1px 0 color-mix(in srgb, white 65%, transparent);
}
.bar {
  margin-top: auto;
  height: 6px;
  border-radius: 999px;
  background: color-mix(in srgb, var(--ink) 12%, white);
}
.bar i {
  display: block;
  width: var(--p, 0%);
  height: 100%;
  border-radius: inherit;
  background: var(--ink);
}
.card.honey .bar i { background: var(--accent); }
Les jauges ne s’animent pas. 68, 40 et 55 sont des largeurs finales.

.rows { display: flex; flex-direction: column; gap: var(--space-1); margin-top: var(--space-2); }
.row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: var(--space-1) var(--space-2);
  padding: 10px 12px;
  border-radius: 16px;
  background: var(--sheen);
  box-shadow: inset 0 1px 0 color-mix(in srgb, white 14%, transparent);
}
.row > span { min-width: 4.5rem; }
.row b { text-align: right; }

.cal {
  display: grid;
  grid-template-columns: repeat(7, minmax(0, 1fr));
  gap: 6px;
  margin-top: var(--space-2);
  text-align: center;
  font-size: 12px;
}
.cal > span {
  min-height: 40px;
  display: grid;
  place-items: center;
  border-radius: 10px;
  color: var(--muted);
}
.cal .day { color: var(--cream); }
.cal .today {
  background: transparent;
  color: var(--cream);
  font-weight: 700;
  box-shadow: inset 0 0 0 1.5px color-mix(in srgb, var(--cream) 55%, transparent);
}
.cal .soon {
  background: transparent;
  color: var(--cream);
  box-shadow: inset 0 0 0 1px color-mix(in srgb, var(--mist) 70%, transparent);
}
Aujourd’hui est un anneau crème, pas un aplat accent. Demain est un anneau brume. Pas de pastille sous les jours.

.note {
  display: grid;
  grid-template-columns: 36px 1fr;
  gap: 10px;
  padding: 10px 0;
  border-radius: 12px;
}
.note .avatar {
  width: 36px;
  height: 36px;
  font-size: 12px;
  box-shadow: inset 0 1px 0 color-mix(in srgb, white 70%, transparent);
}
.note p { margin: 2px 0 0; }

.list { display: flex; flex-direction: column; gap: var(--space-1); margin-top: var(--space-2); }
.people, .events {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--space-2);
  margin-top: var(--space-2);
}
.story, .person, .event {
  display: grid;
  grid-template-columns: 1fr auto;
  align-items: center;
  gap: var(--space-1) var(--space-3);
  padding: 14px 16px;
  border-radius: 18px;
  background: var(--sheen);
  box-shadow: inset 0 1px 0 color-mix(in srgb, white 12%, transparent);
}
.person, .event { grid-template-columns: 56px 1fr; }
.person .avatar, .event .avatar { width: 56px; height: 56px; }
.story strong, .person strong, .event strong { display: block; }
.story div span, .person div span, .event div span { color: var(--muted); font-size: 13px; }

Focus visible sur .story, .person, .event, .card, .note, .row :
  outline: 2px solid var(--focus);
  outline-offset: 2px;
Ces blocs ne sont pas des liens. Le contour existe s’ils reçoivent le focus.

.featured {
  background: linear-gradient(180deg, var(--sand-hi), var(--honey) 62%, var(--sand-lo));
  color: var(--ink);
  box-shadow: var(--lift);
}
.featured div span { color: var(--ink-soft); }
.featured .avatar {
  background: linear-gradient(180deg, var(--accent-top), var(--accent));
  color: var(--cream);
}
Donc Facilitation et Daily ont un avatar bleu marine à lettres crème. Les autres avatars restent miel, brume ou lin à lettres encre. La story featured n’a pas d’avatar : seul son fond sable et son ombre --lift la distinguent.

.sheet { position: relative; min-height: min(280px, 50dvh); }
.veil { display: none; }
.veil p { margin: 0; color: var(--muted); }
thinking-orb { display: block; width: 64px; height: 64px; margin-inline: auto; }

html.is-loading .veil {
  position: fixed;
  z-index: 30;
  top: var(--veil-top);
  right: var(--shell-pad);
  bottom: var(--shell-pad);
  left: var(--veil-left);
  display: grid;
  place-content: center;
  justify-items: center;
  gap: var(--space-2);
  border-radius: 26px;
  background: var(--veil-scrim);
  pointer-events: none;
}
Le voile est fixé dans l’écran visible, sous la barre et à droite de la colonne rail. Il n’est pas un overlay absolute au milieu d’une page haute. Il ne capte aucun clic.

html.is-loading:not(.is-revealing):not(.is-leaving) .sheet-body {
  clip-path: inset(0 100% 0 0);
}
html.is-loading[data-from="back"]:not(.is-revealing):not(.is-leaving) .sheet-body {
  clip-path: inset(0 0 0 100%);
}
Avant la révélation, le contenu est masqué depuis la droite. Si l’on vient d’une page d’index plus grand (navigation arrière), il est masqué depuis la gauche.

html.is-loading.is-revealing .veil,
html.is-loading [data-ready="true"] .veil { display: none; }
html.is-loading [data-ready="true"] .sheet-body { clip-path: inset(0 0 0 0) !important; }
Dès que le wipe commence, le voile disparaît pour ne pas couvrir le masque. Pas de fondu d’opacité sur le voile ni sur le contenu.

@media (max-width: 1280px) and (min-width: 981px) {
  .grid {
    grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
    grid-template-areas:
      "profile work"
      "detail calendar"
      "inbox inbox";
  }
  .cards { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .card.blush { grid-column: 1 / -1; }
}
@media (max-width: 980px) {
  .grid, .cards { grid-template-columns: 1fr; }
  .grid { grid-template-areas: "profile" "work" "detail" "calendar" "inbox"; }
  .card.blush { grid-column: auto; }
  html.is-loading .veil {
    top: calc(var(--rail-narrow-height) + env(safe-area-inset-top, 0px));
    left: calc(var(--shell-pad) + env(safe-area-inset-left, 0px));
    right: calc(var(--shell-pad) + env(safe-area-inset-right, 0px));
    bottom: var(--shell-pad);
  }
}
@media (max-width: 720px) {
  .people, .events { grid-template-columns: 1fr; }
}

# 10. motion.css

Tout le mouvement spatial est dans @media (prefers-reduced-motion: no-preference).

.pane:not(.rail):not(.nav) { transition: scale var(--dur-pane) var(--ease-enter); }
@starting-style { .pane:not(.rail):not(.nav) { scale: 0.985; } }
Les panneaux verre naissent à 98,5 % et grandissent jusqu’à 1. Le rail et la nav pilule ne scalent pas.

html.nav-ready .mark { transition: transform var(--dur-mark) var(--ease-soft); }
html.is-repeat.nav-ready .mark { transition-duration: var(--dur-mark-quick); }
Cette transition CSS est le secours. Le déplacement réel au clic est aussi posé en inline par nav.js (transform uniquement). width et height du mark changent sans transition, d’un coup, pour que la pastille reste centrée pendant le trajet.

.story, .person, .event, .note {
  transition:
    background-color var(--dur-micro) var(--ease-soft),
    box-shadow var(--dur-micro) var(--ease-soft);
}
.story:hover, .person:hover, .event:hover, .note:hover {
  box-shadow:
    inset 0 1px 0 color-mix(in srgb, white 18%, transparent),
    inset 0 0 0 1px color-mix(in srgb, white 16%, transparent);
}
.story:active, .person:active, .event:active { scale: 0.995; }

Élastique de fin de scroll, sans écouteur scroll :
@supports ((animation-timeline: scroll()) and (animation-range: 0% 100%)) {
  @media (prefers-reduced-motion: no-preference) {
    .shell {
      animation-name: shell-end-elastic;
      animation-duration: 0.9s;
      animation-timing-function: var(--spring-fallback);
      animation-timing-function: var(--spring);
      animation-fill-mode: both;
      animation-timeline: scroll(root);
      animation-range: 88% 100%;
    }
  }
}
@keyframes shell-end-elastic {
  0% { translate: 0 0; }
  42% { translate: 0 -9px; }
  100% { translate: 0 0; }
}
La seconde animation-timing-function écrase la première quand linear() est supporté. Le fallback cubique ne s’applique qu’aux navigateurs sans linear(). Le dépassement est de 9 px vers le haut entre 88 % et 100 % du scrollport racine, puis le ressort revient. overscroll-behavior: contain est déjà sur body.

@media (prefers-reduced-motion: reduce) {
  .pane, .veil, .sheet-body, .mark, .story, .person, .event, .note, .shell {
    transition: none;
    animation: none;
  }
  @starting-style { .pane { scale: 1; } }
}
Sous réduction : la pastille se pose, la page apparaît entière, l’orbe reste une image fixe, les changements de couleur demeurent. N’impose pas animation-duration: 0.01ms sur tout le document.

Propriétés animables : scale, translate, opacity, filter, transform, clip-path, background-color, box-shadow. Interdit d’animer top, left, width, height.

Interdit : remplacer un nœud par un autre, fondu d’opacité du contenu, view transition qui substitue un bloc, clignotement (rien ne flashe plus de trois fois par seconde), plusieurs accents simultanés, ressort sur la pastille.

# 11. Orbe — thinking-orbs 0.3.2

Toute attente est <thinking-orb>. Pas d’autre indicateur.

Intègre le moteur thinking-orbs 0.3.2, MIT, copyright 2026 Jakub Antalik, comme script classique sample/js/orbs.js. Conserve l’avis MIT. Première ligne :

// thinking-orbs 0.3.2, MIT, Jakub Antalik. Script classique, ouvrable sans serveur.

N’écris pas une approximation « trois points qui pulsent ». Le rendu est un canvas de points (et de segments pour la toile), encre claire sur thème sombre, projection 3D, tri par profondeur. Si tu ne peux pas copier le moteur 0.3.2 tel quel, reproduis-en le contrat ci-dessous avec les mêmes modes, les mêmes presets et le même cycle de vie. Le script ne doit contenir aucun export ESM.

Élément custom thinking-orb.
observedAttributes : state, size, theme, speed, paused.
customElements.define("thinking-orb", …).

États et libellés aria, role="img" posé par l’élément :
  working    Travail en cours       mode orbits
  searching  Recherche en cours     mode globe
  solving    Résolution en cours    mode rubik
  listening  Écoute en cours        mode wave
  connecting Connexion en cours     mode web
  weaving    Assemblage en cours    mode braid
  composing  Composition en cours   mode ribbon
  breathing  Réflexion en cours     mode ring
  shaping    Mise en forme en cours mode morph
État inconnu ou absent : working.
size acceptée : 20 ou 64. Toute autre valeur, y compris l’absence, retombe sur 64. Le preset 32 existe dans la table mais l’élément ne l’accepte pas.
theme="dark" sur toutes les pages de l’échantillon : points clairs. theme="light" force des points sombres. theme absent ou "auto" : cherche un ancêtre data-theme="dark|light" ou une classe .dark / .light ; sinon prefers-color-scheme.
speed : multiplicateur du speed du preset, défaut 1. L’échantillon ne le pose pas.
paused : attribut booléen. Sa présence fige l’image. Le JS d’échantillon le pose quand le voile se retire, et le retire quand une attente recommence.

Canvas interne aria-hidden="true". Style CSS width/height = size px. Résolution interne = size × min(2, devicePixelRatio). Chaque frame : setTransform(dpr), clearRect, peindre.

Cycle de vie :
- connectedCallback : crée le canvas s’il manque, écoute prefers-reduced-motion, prefers-color-scheme, visibilitychange, et un IntersectionObserver.
- Hors écran, ou onglet hidden : cancelAnimationFrame, plus de boucle.
- Retour visible : relance si pas reduced et pas paused.
- attributeChangedCallback si connecté : stop puis redessine.
- disconnectedCallback : stop, disconnect observer, retire les écouteurs.
- reduced ou paused : une seule peinture à t = 0.6 seconde de temps d’animation, pas de rAF.
- sinon : peinture immédiate à (performance.now()/1000) × speed, puis rAF tant que visible.
- aria-label : si absent, ou s’il est déjà l’un des neuf libellés français, le remplacer par le libellé de l’état courant. Un aria-label personnalisé qui n’est pas dans cette liste est conservé. L’échantillon n’en met pas : les libellés français s’appliquent. Le <p> sous l’orbe est un texte visible distinct (Lecture du tableau, etc.).

Presets size 64 (ceux du voile) et size 20. Champs : speed, count, size (facteur de rayon), extra optionnel.

orbits 64 : speed 1.885, count 1, size 1
orbits 20 : speed 3.9, count 0.238, size 2.4
globe 64 : speed 2.015, count 0.42, size 1.15, extra scanMul 4.08, dimBase 0.45
globe 20 : speed 2.665, count 0.105, size 1.75, extra scanMul 4.335, dimBase 0.45
rubik 64 : speed 1.82, count 0.35, size 1.05
rubik 20 : speed 1.95, count 0.088, size 1.9
wave 64 : speed 4.388, count 0.341, size 1
wave 20 : speed 3.998, count 0.105, size 1.6
web 64 : speed 3.315, count 1.35, size 0.95
web 20 : speed 6.63, count 0.25, size 1.52
braid 64 : speed 1.625, count 0.5, size 1
braid 20 : speed 2.75, count 0.1125, size 1.36
ribbon 64 : speed 2.34, count 0.25, size 0.85, extra spin 0, bandMul 3.9, wobMul 1
ribbon 20 : speed 3.12, count 0.051, size 1.073, extra spin 0, bandMul 4.94, wobMul 1
ring 64 : speed 3.24, count 0.25, size 0.956, extra spin 0, bandMul 3.627, wobMul 0.368
ring 20 : speed 3.78, count 0.028, size 1.622, extra spin 0, bandMul 3.968, wobMul 0.565
morph 64 : speed 2.405, count 0.702, size 0.395, extra spread 1.45
morph 20 : speed 2.08, count 0.53, size 1.011, extra spread 1.45

Profils de base avant scale count/size :
globe : latRings 17, lonDensity 44, rBase 0.6, rDepth 1.7, rBoost 1, inkFar 0.62, inkSpan 0.54, rsPow 0.6, rMin 0.3
orbits : orbitN 12, ghostN 40, ghostR 0.9, ghostA 0.5, particles 3, partR 1.2, partRDepth 1.6, rsPow 0.6, rMin 0.3
rubik : latRings 15, lonDensity 40, moveCount 14, rBase 0.6, rDepth 1.7, rActive 0.3, inkFar 0.62, inkSpan 0.54, rsPow 0.6, rMin 0.3
wave : rings 15, lonDensity 40, rBase 0.6, rDepth 1.7, rsPow 0.6, rMin 0.3
web : nodeN 30, thr 0.72, signals 5, nodeR 1.4, nodeRDepth 1.8, lineW 0.8, rsPow 0.6, rMin 0.3
braid : strandN 52, turns 3, ghostN 150, rBase 1.2, rDepth 1.8, rsPow 0.6, rMin 0.3
ribbon : lanes 5, segs 88, ghostN 150, rBase 1.1, rDepth 1.7, rsPow 0.6, rMin 0.3
ring : mêmes lanes/segs/rayons que ribbon, ghostN 0, faceOn 1 (anneau de face, ondulation sur le rayon, pas de sphère fantôme, pas d’inclinaison caméra)
morph : nuage de points qui se déforme, spread 1.45 via extra

Lecture visuelle des neuf modes, thème dark, encre claire :
- searching / globe : sphère de points en rotation avec un balayage qui éclaircit une bande (scanMul, dimBase). C’est l’orbe du tableau.
- weaving / braid : tresse de brins autour d’un volume, fantômes derrière. C’est l’orbe du sprint.
- listening / wave : anneaux horizontaux qui ondulent. C’est l’orbe de l’équipe.
- composing / ribbon : ruban à cinq voies qui tourne, avec un nuage fantôme. C’est l’orbe des rituels.
- working / orbits : anneaux orbitaux et quelques particules.
- solving / rubik : sphère dont des tranches tournent (moveCount).
- connecting / web : nœuds reliés si proches, signaux qui voyagent sur les arêtes.
- breathing / ring : anneau face caméra, sans fantôme.
- shaping / morph : masse qui change de silhouette.

count ≠ 1 multiplie les comptes du profil (anneaux, nœuds, brins, particules). size ≠ 1 multiplie les rayons. extra écrase les clés homonymes. Le temps passé au peintre est en secondes déjà multiplié par speed. Les points trop petits (sous rMin 0.3 après mise à l’échelle) sont écartés. Peinture : disques fill, segments stroke, alpha et blancheur par point, ordre de profondeur.

Pages de l’échantillon, rappel :
tableau searching, sprint weaving, équipe listening, rituels composing. Tous size 64 theme dark.

# 12. boot.js

S’exécute immédiatement, pas en IIFE fléchée. Première instruction :

document.documentElement.classList.add("is-loading");

Puis un bloc qui lit la config avec repli si Sample manque :
pages par défaut les quatre fichiers, repeatWindow 4000, failsafe 2200.

Nom de la page courante : dernier segment de location.pathname, avant le ?, ou Sample.entry. here = index dans pages, ou -1.

handoff local { glided:false, repeat:false, from:null }.

readStore / writeStore enveloppent sessionStorage. Toute exception pose documentElement.dataset.storage = "off" et readStore renvoie null. N’interromps pas le script.

Query, dans try :
- from : si le paramètre est présent, handoff.from = Number(from). S’il est ≥ 0, here ≥ 0 et différent, dataset.from = "forward" si prev < here, sinon "back". Écris sessionStorage nav-slot = String(prev).
- g === "1" : handoff.glided = true, nav-glided = "1".
- r === "1" : when = Number(at) ou Date.now() si at absent. handoff.repeat = true. nav-again = "1", nav-at = String(when). Si Date.now() - when < repeatWindow, ajoute la classe is-repeat.
- Si from, g, r ou at est présent : history.replaceState(null, "", pathname + hash) pour nettoyer la query. Le file:// ne partage pas toujours sessionStorage entre fichiers : la query est le vrai handoff, le storage est le secours, l’URL visible redevient propre.

Second try, storage :
- si handoff.glided est encore false et nav-glided === "1", glided = true.
- si is-repeat est absent, nav-again === "1" et nav-at est dans la fenêtre de 4000 ms, repeat = true et ajoute is-repeat.
- si handoff.from est encore null et nav-slot existe : from = ce nombre, et si dataset.from n’est pas déjà posé et les index diffèrent, pose forward ou back comme ci-dessus.
Exception : dataset.storage = "off".

Puis Sample.handoff = handoff.

Filet : setTimeout 2200 ms. Pour chaque [data-load] dont dataset.ready n’est pas déjà "true" : ready = "true", aria-busy="false", .veil aria-hidden="true", thinking-orb paused="", .sheet-body.inert = false. S’il est déjà prêt, ne rien refaire. Ce filet ne doit pas rallumer le voile.

# 13. storage.js

IIFE (() => { ... })();

Sample.store(key, value) :
- si le probe a échoué, retourne null sans toucher au storage.
- value === undefined : return sessionStorage.getItem(key).
- value === null : sessionStorage.removeItem(key), return null.
- sinon : sessionStorage.setItem(key, value), return value.
- exception : ok = false, dataset.storage = "off", return null.

Au chargement, probe : setItem("__sample_probe__", "1") puis removeItem. Échec : ok = false et dataset.storage = "off".
Sample.storageOk = fonction qui renvoie ok.

Clés utilisées ailleurs : nav-slot, nav-glided, nav-again, nav-at. Pas d’autre clé.

# 14. chrome.js

IIFE. Lit Sample.navItems. Si vide, return.
page = dernier segment du pathname sans query, ou Sample.entry.

syncNav(nav, mode) :
- s’assure qu’un span.mark aria-hidden="true" est le premier enfant (le créer et prepend si absent).
- pour chaque item, réutilise le <a> de même index ou en crée un.
- href = item.href.
- mode "rail" : aria-label = label, innerHTML = '<svg viewBox="0 0 24 24" aria-hidden="true">' + item.icon + '</svg>'.
- mode "text" : textContent = label, retire aria-label.
- si item.href === page, aria-current="page", sinon retire aria-current.
- supprime les <a> en trop.

Applique syncNav à chaque .rail en mode rail, puis à chaque .nav en mode text.
Ainsi le HTML et config.js ne peuvent pas diverger après le script. Les deux doivent quand même naître identiques.

# 15. nav.js

IIFE. Publie Sample.nav.

navs = [...document.querySelectorAll(".rail, .nav")] donc le rail d’abord.
reduce = matchMedia("(prefers-reduced-motion: reduce)").matches, lu une fois.

shown(nav) : nav.offsetParent !== null OU getComputedStyle(nav).position === "fixed".
La barre téléphone est fixed : offsetParent peut être null, elle compte quand même comme visible. La .nav en display:none ne l’est pas.

snap(value) : arrondi au devicePixelRatio (step = dpr || 1, Math.round(value * step) / step).

box(link) : { x: snap(offsetLeft), y: snap(offsetTop), w: snap(offsetWidth), h: snap(offsetHeight) }.
Coordonnées relatives au nav positionné, pas au viewport.

paint(mark, rect) :
  mark.style.width = rect.w + "px"
  mark.style.height = rect.h + "px"
  mark.style.transform = "translate(" + rect.x + "px, " + rect.y + "px)"

place() : pour chaque nav visible qui a un lien aria-current et un .mark :
  transition inline "none", paint sur ce lien, style.scale = "1".

moveMark(nav, link, from, land, quick) :
  si mark, link ou shown manquent, return sans poser nav-ready.
  to = box(link). Si to.w ou to.h est 0, return.
  annule mark.getAnimations() s’il existe.
  style.transition = "none", style.scale = "1".
  si from est fourni et reduce est false :
    width/height deviennent ceux de la cible tout de suite
    transform initial = translate du centre de from vers la taille de to :
      x = from.x + (from.w - to.w) / 2
      y = from.y + (from.h - to.h) / 2
    La pastille change de taille instantanément et reste centrée sur l’ancienne entrée, puis glisse.
  sinon paint(mark, to) directement.
  documentElement.classList.add("nav-ready").
  si reduce ou land : paint(mark, to) et return. Pas de trajet.
  sinon : lecture de getBoundingClientRect() pour flusher, puis double requestAnimationFrame, puis
    transition inline = "transform " + (quick ? markQuickMs : markMs) / 1000 + "s var(--ease-soft)"
    paint(mark, to).
  Seul transform est dans la transition inline. width et height ont déjà sauté.

# 16. load.js

IIFE. Publie Sample.load. ticket compteur entier, démarre à 0.
soft = Sample.easeSoft. t = Sample.timings. reduce = Sample.nav.reduce.

clearBody(body) : si body, style.clipPath = "" et annule ses animations WAAPI.

setBusy(panel, busy) :
  body = .sheet-body, veil = .veil, orb = thinking-orb.
  aria-busy "true" ou "false".
  body.inert = busy.
  si busy : veil retire aria-hidden, orb retire paused.
  sinon : veil aria-hidden="true", orb setAttribute("paused", "").

reveal(panel, full) :
  setBusy(panel, false) d’abord : le voile se masque via aria, et la classe is-revealing plus bas le display:none.
  open() final : dataset.ready = "true", body.inert = false, clearBody, retire is-revealing.
  si reduce, ou pas de body, ou pas de body.animate : open() immédiat et return.
  back = documentElement.dataset.from === "back".
  start = back ? "inset(0 0 0 100%)" : "inset(0 100% 0 0)"
  early = back ? "inset(0 0 0 48%)" : "inset(0 48% 0 0)"
  mid   = back ? "inset(0 0 0 12%)" : "inset(0 12% 0 0)"
  ajoute is-revealing (le CSS cache alors le voile).
  clearBody, puis body.style.clipPath = start, puis getBoundingClientRect() pour flusher.
  body.animate trois keyframes plus la fin :
    offset 0    clipPath start
    offset 0.36 clipPath early
    offset 0.72 clipPath mid
    offset 1    clipPath "inset(0 0 0 0)"
  duration full ? revealFull 520 : revealShort 340
  easing soft, fill "forwards"
  anim.finished.then(open).catch(open)
  Le wipe est un balayage en trois temps, ease-soft, sans palier qui sursaute. Avant : le masque se retire vers la gauche (le contenu entre par la gauche). Arrière : miroir, le contenu entre par la droite.

play(full) :
  mine = ++ticket
  retire is-revealing et is-leaving
  pour chaque [data-load] :
    dataset.ready = "false"
    setBusy(true)
    clearBody(sheet-body)
    setTimeout(wait, ...) où wait = reduce ? 0 : full ? 900 : 420
    au timeout, si mine === ticket, reveal(panel, full)
  Un second play avant la fin incrémente ticket : le timeout précédent ne révèle plus.

leaveTo(href, forward, repeat) :
  Le paramètre href n’est pas utilisé pour naviguer ici ; l’appelant garde l’URL. La fonction prépare seulement la sortie.
  ajoute is-leaving
  dataset.leave = forward ? "forward" : "back"
  wait = reduce ? 0 : repeat ? 180 : 300
  si motion autorisé et body.animate :
    annule les animations du .sheet-body
    forward :
      0    inset(0 0 0 0)
      0.40 inset(0 0 0 18%)
      0.78 inset(0 0 0 55%)
      1    inset(0 0 0 100%)
    back, miroir (les insets mangent le côté droit) :
      0    inset(0 0 0 0)
      0.40 inset(0 18% 0 0)
      0.78 inset(0 55% 0 0)
      1    inset(0 100% 0 0)
    duration wait, easing soft, fill forwards
  return wait
  La sortie (300, ou 180 si répétition) reste plus courte que l’entrée (520 / 340).

Le contenu ne fait jamais un fondu d’opacité. Il est découvert ou recouvert par clip-path.

# 17. shell.js

IIFE. Branche les clics, le resize, le bfcache et le premier chargement.

pageName(href) : dernier segment, sans query, ou Sample.entry si vide.

withHandoff(href, meta) : new URL(href, location.href), puis
  si meta.from est un nombre ≥ 0 : searchParams from = cet index
  si meta.glided : g=1
  si meta.repeat : r=1 et at = meta.at ou Date.now()
  return url.href (URL absolue, y compris en file://)

settle(glided) :
  prev = (handoff.from != null && !glided) ? String(handoff.from) : store("nav-slot")
  store("nav-glided", null) et handoff.glided = false
  links = les <a> du premier nav (le rail)
  here = index du lien aria-current, ou -1
  si here ≥ 0, store("nav-slot", String(here))
  pour chaque nav :
    current = son <a> de même index here
    previous = si !glided et prev non null, l’<a> d’index Number(prev), sinon null
    from = previous existe et n’est pas current ? box(previous) : null
    moveMark(nav, current, from, land=glided, quick=is-repeat)
  Donc : arrivée avec g=1, la pastille se pose (land) sans refaire le trajet déjà joué sur la page précédente. Arrivée froide ou via storage seulement, elle part de l’ancienne case si on la connaît. Premier visite : from null, elle se peint sur la case courante et nav-ready retire le fond dupliqué du lien.

again() : nav-at numérique et Date.now() - at < 4000.

click sur document, cible .rail a ou .nav a via closest :
  ignore si bouton ≠ 0 ou si meta, ctrl, shift ou alt. Le clic modifié laisse le navigateur ouvrir l’onglet.
  preventDefault sur le clic simple.
  si le lien a déjà aria-current="page" :
    si reduce, return.
    mark = le .mark du nav parent de ce lien seulement (closest("nav")), pas les deux barres.
    annule ses WAAPI, puis mark.animate(
      [{ scale: 1 }, { scale: 1.025, offset: 0.45 }, { scale: 1 }],
      { duration: 300, easing: soft }
    )
    un seul cycle. Pas de @keyframes CSS concurrent. return. On ne recharge pas la page.
  sinon :
    clearTimeout(leave)
    repeat = again() avant d’écrire le nouveau nav-at
    href = attribut href
    here = index du fichier courant dans Sample.pages
    next = index de la cible
    forward = next >= here
    now = Date.now()
    pour chaque nav :
      safe = CSS.escape(href) si disponible, sinon échappe \ et "
      twin = a[href="safe"] dans ce nav
      current = [aria-current=page]
      moveMark(nav, twin, from = reduce ou pas de current ? null : box(current), land=false, quick=repeat)
      icon = twin.querySelector("svg")
      si icon et !reduce et shown(nav) :
        annule les WAAPI de l’icône
        icon.animate(
          [{ filter: "blur(4px)" }, { filter: "blur(0px)" }],
          { duration: repeat ? 160 : 200, easing: soft }
        )
    store nav-at = String(now), nav-again = repeat ? "1" : "0", nav-glided = "1"
    target = withHandoff(link.href, { from: here, glided: true, repeat, at: now })
    wait = leaveTo(target, forward, repeat)
    leave = setTimeout(() => { location.href = target }, wait)

La pastille part dans le même tour que le clic, sans attendre la fin de l’animation. La navigation suit après la sortie (0, 180 ou 300 ms). Un second clic avant ce timeout annule le précédent et raccourcit si le clic tombe dans les 4000 ms du nav-at précédent. L’état final de la pastille est immédiat : elle vise déjà la nouvelle entrée.

resize : cancelAnimationFrame puis requestAnimationFrame(place). Un seul frame. place recolle les marks sans animation (transition none).

pageshow : si event.persisted (retour bfcache) :
  clearTimeout(leave)
  store("nav-glided", null)
  retire is-leaving et is-revealing
  delete dataset.leave
  place()
  chaque [data-load] : ready true, setBusy false, clearBody
  Pas de nouvelle attente au retour arrière du navigateur.

Bouton [data-reload] :
  now = performance.now()
  short = now - last < 4000
  last = now
  play(!short)
  Premier clic : attente 900 puis révélation 520. Clic suivant dans les 4 s : attente 420 puis révélation 340. Pas de navigation, pas de pulsation, pas de classe is-repeat. Le bouton ne change pas d’icône.

Démarrage, à la fin du script :
  glided = handoff.glided ou store("nav-glided") === "1"
  play( !(glided || is-repeat) )
    arrivée après un clic de nav (g=1) ou répétition : play(false), court
    ouverture directe ou Recharger pleine : play(true), long
  last = performance.now() pour que le premier Recharger manuel dans les 4 s soit court aussi
  settle(glided)

Accusé de réception : is-loading est posé dans le head, donc le voile est là au premier paint, bien avant 400 ms. Au clic de navigation, la pastille bouge dans le même frame. Au Recharger, play remet aria-busy et le voile sans attendre le délai de 420 ou 900 : setBusy(true) est synchrone, le timeout ne fait que retarder reveal.

# 18. Sens du masque

Index des pages : tableau 0, sprint 1, équipe 2, rituels 3.
Aller vers un index supérieur ou égal : forward. Le contenu sort en se faisant manger par la gauche (inset gauche qui grandit) et la page suivante entre depuis la gauche (clip initial côté droit qui se retire).
Aller vers un index inférieur : back, miroir.
Égalité d’index impossible pour deux pages différentes. Si l’index est -1, next >= here peut être vrai : traite ça comme forward.

data-from est posé sur <html> par boot, pas sur .sheet. data-leave est posé par leaveTo. is-loading, is-revealing, is-leaving, is-repeat, nav-ready sont des classes de <html>.

# 19. Règles de mouvement à respecter en même temps

- Confirmation : un clic sur l’entrée déjà active produit une pulsation scale 1 → 1.025 → 1, un cycle, 300 ms, ease-soft, WAAPI, sur la pastille de la barre cliquée.
- Apparition : le même nœud reste. Les panneaux verre (hors rail et nav) grandissent depuis scale 0.985 via @starting-style et transition-behavior implicite de @starting-style. Rien n’est échangé.
- Icône : le SVG de destination passe par blur(4px) puis blur(0). Ce n’est pas un second élément. L’icône inactive ne bouge pas.
- Répétition dans 4000 ms : pastille 220 ms au lieu de 360, flou 160 au lieu de 200, sortie 180 au lieu de 300, et si c’est un Recharger, attente 420 et révélation 340. L’état final ne tarde pas.
- Fitts : cibles 42×42 sur le rail, 38 px de haut avec 16 px de padding dans la nav, bouton Recharger en pilule. La pastille vient sous le pointeur, on ne renvoie pas l’utilisateur loin.
- Hick : quatre destinations et un bouton Recharger. Pas de menu, pas de filtre, pas de dialogue.
- Doherty : retour visible en moins de 400 ms (voile déjà peint, pastille immédiate, setBusy synchrone).
- Reduced motion : pas de trajet, pas de wipe, pas de flou, pas d’élastique, pas de scale d’entrée, orbe figé à t=0.6. L’information reste.

# 20. Couleurs, rappel d’usage

Fond : #0a0e1a, mesh bleu froid à gauche (vers 16 % / 8 %), chaleur corail à droite (vers 70 % / 78 %), cannelures verticales.
Texte sur verre : --cream. Secondaire : --muted (crème à 94 % d’opacité via color-mix).
Texte sur miel, brume, lin, cartes et avatars clairs : --ink #10233f. Secondaire de carte : --ink-soft.
Accent unique #0e4c8a : contour de pastille (mélange 70 % avec blanc), filet du bouton Recharger (38 %), barre de la carte honey, avatar des blocs .featured, ombre --lift.
Focus : #f6d7a8, 2 px, offset 2 px.
Cartes : honey sable #fff6ea → #f3e4cc → #ead7ba ; mist bleu lavé ; blush lin. Une honey mise en avant, les deux autres plus plates.
Verre : #0c1428 à 72 % en secours, ou #0a1224 à 42 % avec blur(20px) saturate(1.35), reflet blanc en haut, bord blanc 14 %, ombre large froide #02050c.
Rail opaque : #152038 → #0e1628 → #0a101c.
Voile : #080c16 à 62 %, radius 26 px, ne bloque pas les pointeurs.

# 21. Contrôle de conformité

Avant de t’arrêter, vérifie sans serveur, en ouvrant les fichiers :

1. index.html remplace l’URL par pages/tableau.html.
2. Les quatre pages s’affichent en file:// avec le fond mesh, les cannelures, le rail opaque et les panneaux flous.
3. Tableau : grille profil / travaux / fiche / calendrier / messages, h1 sr-only « Tableau », 11 décembre en anneau crème aria-current=date, 12 en anneau brume, messages Léa LD, Inès IN mist, Marc MA blush.
4. Sprint, Équipe, Rituels : un h1 visible, une seule carte .featured, textes exacts de la section 5.
5. Premier chargement direct : voile tout de suite, orbe searching/weaving/listening/composing selon la page, légende exacte, sheet-body inert, puis wipe d’environ 520 ms après environ 900 ms, voile retiré dès le début du wipe, inert retiré à la fin.
6. Clic Tableau → Sprint : la pastille des deux barres glisse tout de suite et reste centrée, l’icône sprint passe par le flou, le contenu sort en ~300 ms, l’URL de destination a contenu from, g, r, at puis l’URL affichée est nettoyée, l’entrée suivante est courte (~420 + 340) et la pastille ne rejoue pas un second trajet.
7. Clic inverse Sprint → Tableau : data-from=back, masque miroir.
8. Clic sur la page déjà active : une pulsation à 1.025, pas de rechargement.
9. Deux navigations à moins de 4 s : durées courtes (220 / 160 / 180).
10. Recharger : long puis, dans les 4 s, court. L’orbe reprend (paused retiré) puis se fige.
11. À 800 px de large : rail fixed horizontal, quatre parts égales, nav texte masquée, voile sous la barre, grille en une colonne. La barre n’a pas de backdrop-filter.
12. À 1100 px : profil|travaux, fiche|calendrier, messages pleine largeur, carte blush pleine largeur.
13. prefers-reduced-motion : pas de translation de pastille, pas de clip animé, orbe immobile, contenu lisible.
14. Focus clavier : anneau #f6d7a8 sur les liens, le bouton, et les blocs focusables.
15. Aucun nom hors Équipe IS, Léa, Inès, Marc. Aucune couleur hors tokens. Aucun fichier hors de l’arborescence de la section 2.
16. Les scripts n’ont pas type="module". orbs.js définit <thinking-orb> et s’exécute en file://.
17. sessionStorage indisponible : data-storage="off", la navigation fonctionne quand même grâce à la query.
18. Retour bfcache : pas de voile bloqué, pastille alignée, contenu visible.
