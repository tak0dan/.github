# Pull Request

<!-- Read CONTRIBUTING.md first. Remove the lines that do not apply; do not delete a section, write "n/a" and why. -->

## Description

- What changes and why (link the issue: `Fixes #`).
- Dependencies: packages, other PRs, repositories that must change together.
- Which repository, sun (Sol, Sirius, Betelgeuse, Capella, Polaris, Canopus, Eirwen, Eliz, Priorus, Midra, Temple, ...) and tool this touches.

## Type of change

- [ ] **Bug fix** (non-breaking, fixes an issue)
- [ ] **New feature** (non-breaking, adds functionality)
- [ ] **Breaking change** (existing behaviour or installed systems change; describe the migration)
- [ ] **New package or repository** (own repository, see "Packaging" below)
- [ ] **Documentation**, **art** or **translation** only
- [ ] **Technical debt** (no behaviour change)

## Tests (required)

- [ ] I added or updated automated tests that fail without this change (unit tests on fake roots, container tests, or QEMU tests as fits).
- [ ] Tests run with a scratch `HOME` and fake roots: they never touch real `/etc`, real block devices, the user's real queue or credentials.
- [ ] The full suite of this repository passes locally. Paste the command and the summary line:

```
<command>
<result: N run, 0 failed>
```

- [ ] Anything failing already on a clean `main` is listed here with proof, not hidden.
- [ ] For installer, boot, update or system changes: I ran it in a VM (QEMU) and describe what I saw: ISO or commit, firmware (UEFI/BIOS), file system, result.
- [ ] I list what I did **not** test.

## Compatibility

- [ ] Works for every sun the change reaches. Arch-based suns keep **offline installation** (nothing they need is fetched at install time unless the network exists and the installer prefers it).
- [ ] Dependencies are declared as "this version or higher" and detected, not hardcoded (no pinned versions, names or paths that can be looked up).
- [ ] UEFI and BIOS, ext4 and Btrfs, encrypted and plain: checked or not affected.
- [ ] Upgrading an **existing installation** works (migration, config files, `.pacnew`); a fresh install works too.
- [ ] Non-Arch suns (NixOS, Gentoo, TempleOS bases): the matching tools repository is updated or the difference is documented (`docs/tools-matrix.md`).
- [ ] Repository order in `pacman.conf` stays: core, extra, multilib, chaotic-aur, sunshine, then others.
- [ ] No regression to Hyprland, Plasma, XFCE or other desktops the change touches (screenshots below).

## Integration with the distribution and its tools

- [ ] Sun definition (`pkgs/sunshine-starmap/flavors/*.json`), installer modules/hooks, the app catalogue (`catalogue.toml`) and the ISO package list agree with the change.
- [ ] `sunshine-update`, `sunshine-doctor`, restore points (snapshots), `bootguard` and `sunshine-repo` still work with it; the doctor reports problems this change can cause.
- [ ] Packaging policy respected: real upstream names, version lowered to n-1 when taking over an upstream package, no wrapper packages, metapackages hold only Sunshine packages, **a new package gets its own repository**.
- [ ] Signing: nothing signs or publishes from this PR; no keys, tokens, passwords or personal data in files, logs or screenshots.
- [ ] Licence: code GPL-3.0-or-later (network services AGPL-3.0-or-later; images under the SunshineOS Image License). Third-party material keeps its owner's licence and notice.
- [ ] Documentation updated: README (English and Ukrainian where both exist), the task hub in `TODO/tasks/`, the site if user-visible.

## Commits

- [ ] Commit messages follow `COMMIT_MESSAGE_GUIDELINES.md`.
- [ ] Commits carry the author's own identity (use the GitHub noreply address); no tool or assistant trailers.
- [ ] The PR is focused: no unrelated changes.

## Screenshots / output

(Required for anything visible: installer pages, themes, wallpapers, desktops, terminal output.)

## Additional context

---

*Українська · Español · Français — the same checklist in three more languages / той самий список ще трьома мовами / la misma lista en tres idiomas más / la même liste en trois autres langues.*

<details>
<summary>Українська</summary>

<!-- Спочатку прочитайте CONTRIBUTING.md. Видаліть рядки, що не стосуються змін; не видаляйте розділ, напишіть «n/a» і причину. -->

## Опис

- Що змінюється і навіщо (посилання на issue: `Fixes #`).
- Залежності: пакети, інші PR, репозиторії, які мають змінюватися разом.
- Якого репозиторію, сонця (Sol, Sirius, Betelgeuse, Capella, Polaris, Canopus, Eirwen, Eliz, Priorus, Midra, Temple, ...) та інструмента це стосується.

## Тип змін

- [ ] **Виправлення помилки** (без порушення сумісності, виправляє issue)
- [ ] **Нова функція** (без порушення сумісності, додає можливості)
- [ ] **Зміна, що ламає сумісність** (змінюється наявна поведінка або встановлені системи; опишіть міграцію)
- [ ] **Новий пакет або репозиторій** (власний репозиторій, див. «Пакування» нижче)
- [ ] Лише **документація**, **графіка** або **переклад**
- [ ] **Технічний борг** (без зміни поведінки)

## Тести (обов'язково)

- [ ] Я додав(ла) або оновив(ла) автоматичні тести, які не проходять без цієї зміни (модульні тести на фальшивих коренях, тести в контейнерах або QEMU — як доречно).
- [ ] Тести запускаються з тимчасовим `HOME` і фальшивими коренями: вони ніколи не торкаються справжніх `/etc`, справжніх блокових пристроїв, реальної черги чи облікових даних користувача.
- [ ] Повний набір тестів цього репозиторію проходить локально. Вставте команду та підсумковий рядок:

```
<команда>
<результат: N запущено, 0 помилок>
```

- [ ] Усе, що вже не проходить на чистій `main`, перелічено тут із доказом, а не приховано.
- [ ] Для змін інсталятора, завантаження, оновлення чи системи: я запустив(ла) це у VM (QEMU) і описую побачене: ISO або коміт, прошивка (UEFI/BIOS), файлова система, результат.
- [ ] Я перелічую те, що **не** тестував(ла).

## Сумісність

- [ ] Працює для кожного сонця, якого стосується зміна. Сонця на основі Arch зберігають **офлайн-встановлення** (нічого потрібного не завантажується під час встановлення, якщо мережі немає; якщо мережа є — інсталятор віддає їй перевагу).
- [ ] Залежності оголошено як «ця версія або вища» та визначаються автоматично, а не прописані жорстко (жодних закріплених версій, назв чи шляхів, які можна визначити).
- [ ] UEFI і BIOS, ext4 і Btrfs, шифрований і звичайний диск: перевірено або не стосується.
- [ ] Оновлення **наявної установки** працює (міграція, файли конфігурації, `.pacnew`); свіже встановлення також працює.
- [ ] Сонця не на Arch (основи NixOS, Gentoo, TempleOS): відповідний репозиторій інструментів оновлено або відмінність задокументовано (`docs/tools-matrix.md`).
- [ ] Порядок репозиторіїв у `pacman.conf` залишається: core, extra, multilib, chaotic-aur, sunshine, потім інші.
- [ ] Немає регресій для Hyprland, Plasma, XFCE чи інших робочих столів, яких стосується зміна (знімки екрана нижче).

## Інтеграція з дистрибутивом та його інструментами

- [ ] Опис сонця (`pkgs/sunshine-starmap/flavors/*.json`), модулі/хуки інсталятора, каталог застосунків (`catalogue.toml`) і список пакетів ISO узгоджені зі зміною.
- [ ] `sunshine-update`, `sunshine-doctor`, точки відновлення (знімки), `bootguard` і `sunshine-repo` усе ще працюють; doctor повідомляє про проблеми, які може спричинити ця зміна.
- [ ] Дотримано політику пакування: справжні назви з upstream, версія знижена до n-1 при перейнятті upstream-пакета, жодних пакетів-обгорток, метапакети містять лише пакети Sunshine, **новий пакет має власний репозиторій**.
- [ ] Підпис: цей PR нічого не підписує і не публікує; жодних ключів, токенів, паролів чи персональних даних у файлах, журналах або знімках екрана.
- [ ] Ліцензія: код — GPL-3.0-or-later (мережеві сервіси — AGPL-3.0-or-later; зображення — за ліцензією SunshineOS Image License). Сторонні матеріали зберігають ліцензію та примітку власника.
- [ ] Документацію оновлено: README (англійською та українською, де є обидві), центр завдань у `TODO/tasks/`, сайт — якщо зміна видима користувачеві.

## Коміти

- [ ] Повідомлення комітів відповідають `COMMIT_MESSAGE_GUIDELINES.md`.
- [ ] Коміти мають власну особу автора (використовуйте адресу noreply від GitHub); жодних приміток інструментів чи асистентів.
- [ ] PR цілеспрямований: без сторонніх змін.

## Знімки екрана / вивід

(Обов'язково для всього видимого: сторінки інсталятора, теми, шпалери, робочі столи, вивід термінала.)

## Додатковий контекст

</details>

<details>
<summary>Español</summary>

<!-- Lee primero CONTRIBUTING.md. Quita las líneas que no apliquen; no borres una sección, escribe «n/a» y el motivo. -->

## Descripción

- Qué cambia y por qué (enlaza la incidencia: `Fixes #`).
- Dependencias: paquetes, otros PR y repositorios que deben cambiar a la vez.
- Qué repositorio, sol (sun: Sol, Sirius, Betelgeuse, Capella, Polaris, Canopus, Eirwen, Eliz, Priorus, Midra, Temple, ...) y herramienta toca.

## Tipo de cambio

- [ ] **Corrección de error** (sin romper compatibilidad, resuelve una incidencia)
- [ ] **Nueva funcionalidad** (sin romper compatibilidad, añade capacidades)
- [ ] **Cambio incompatible** (cambia el comportamiento existente o los sistemas instalados; describe la migración)
- [ ] **Paquete o repositorio nuevo** (repositorio propio, véase «Empaquetado» más abajo)
- [ ] Solo **documentación**, **arte** o **traducción**
- [ ] **Deuda técnica** (sin cambio de comportamiento)

## Pruebas (obligatorio)

- [ ] Añadí o actualicé pruebas automáticas que fallan sin este cambio (pruebas unitarias sobre raíces falsas, pruebas en contenedor o con QEMU, según convenga).
- [ ] Las pruebas se ejecutan con un `HOME` temporal y raíces falsas: nunca tocan el `/etc` real, dispositivos de bloques reales, la cola real del usuario ni sus credenciales.
- [ ] La suite completa de este repositorio pasa en local. Pega el comando y la línea de resumen:

```
<comando>
<resultado: N ejecutadas, 0 fallidas>
```

- [ ] Todo lo que ya falla en un `main` limpio se lista aquí con evidencia, no se oculta.
- [ ] Para cambios del instalador, el arranque, las actualizaciones o el sistema: lo ejecuté en una VM (QEMU) y describo lo observado: ISO o commit, firmware (UEFI/BIOS), sistema de archivos, resultado.
- [ ] Indico lo que **no** probé.

## Compatibilidad

- [ ] Funciona en cada sol al que llega el cambio. Los soles basados en Arch conservan la **instalación sin conexión** (no se descarga nada necesario durante la instalación salvo que haya red y el instalador la prefiera).
- [ ] Las dependencias se declaran como «esta versión o superior» y se detectan, no se fijan a mano (sin versiones, nombres ni rutas fijas que puedan consultarse).
- [ ] UEFI y BIOS, ext4 y Btrfs, cifrado y sin cifrar: comprobado o no afectado.
- [ ] La actualización de una **instalación existente** funciona (migración, archivos de configuración, `.pacnew`); una instalación nueva también.
- [ ] Soles no basados en Arch (bases NixOS, Gentoo, TempleOS): se actualiza el repositorio de herramientas correspondiente o se documenta la diferencia (`docs/tools-matrix.md`).
- [ ] El orden de repositorios en `pacman.conf` se mantiene: core, extra, multilib, chaotic-aur, sunshine y luego los demás.
- [ ] Sin regresiones en Hyprland, Plasma, XFCE u otros escritorios que el cambio toque (capturas abajo).

## Integración con la distribución y sus herramientas

- [ ] La definición del sol (`pkgs/sunshine-starmap/flavors/*.json`), los módulos/ganchos del instalador, el catálogo de aplicaciones (`catalogue.toml`) y la lista de paquetes de la ISO concuerdan con el cambio.
- [ ] `sunshine-update`, `sunshine-doctor`, los puntos de restauración (instantáneas), `bootguard` y `sunshine-repo` siguen funcionando; el doctor informa de los problemas que este cambio pueda causar.
- [ ] Se respeta la política de empaquetado: nombres reales del upstream, versión reducida a n-1 al asumir un paquete upstream, sin paquetes envoltorio, los metapaquetes solo contienen paquetes de Sunshine, **un paquete nuevo tiene su propio repositorio**.
- [ ] Firma: este PR no firma ni publica nada; sin claves, tokens, contraseñas ni datos personales en archivos, registros o capturas.
- [ ] Licencia: código GPL-3.0-or-later (servicios de red AGPL-3.0-or-later; imágenes bajo la SunshineOS Image License). El material de terceros conserva la licencia y el aviso de su titular.
- [ ] Documentación actualizada: README (en inglés y ucraniano donde existan ambos), el centro de tareas en `TODO/tasks/`, el sitio si el cambio es visible para el usuario.

## Commits

- [ ] Los mensajes de commit siguen `COMMIT_MESSAGE_GUIDELINES.md`.
- [ ] Los commits llevan la identidad propia del autor (usa la dirección noreply de GitHub); sin firmas de herramientas ni asistentes.
- [ ] El PR es acotado: sin cambios ajenos.

## Capturas / salida

(Obligatorio para todo lo visible: páginas del instalador, temas, fondos de pantalla, escritorios, salida de terminal.)

## Contexto adicional

</details>

<details>
<summary>Français</summary>

<!-- Lisez d'abord CONTRIBUTING.md. Retirez les lignes sans objet ; ne supprimez pas une section, écrivez « n/a » et la raison. -->

## Description

- Ce qui change et pourquoi (lien vers le ticket : `Fixes #`).
- Dépendances : paquets, autres PR, dépôts qui doivent changer ensemble.
- Quel dépôt, quel soleil (sun : Sol, Sirius, Betelgeuse, Capella, Polaris, Canopus, Eirwen, Eliz, Priorus, Midra, Temple, ...) et quel outil sont concernés.

## Type de changement

- [ ] **Correction de bogue** (sans rupture, corrige un ticket)
- [ ] **Nouvelle fonctionnalité** (sans rupture, ajoute des capacités)
- [ ] **Changement incompatible** (le comportement existant ou les systèmes installés changent ; décrivez la migration)
- [ ] **Nouveau paquet ou dépôt** (dépôt dédié, voir « Empaquetage » ci-dessous)
- [ ] **Documentation**, **graphisme** ou **traduction** uniquement
- [ ] **Dette technique** (aucun changement de comportement)

## Tests (obligatoire)

- [ ] J'ai ajouté ou mis à jour des tests automatisés qui échouent sans ce changement (tests unitaires sur des racines factices, tests en conteneur ou sous QEMU selon le cas).
- [ ] Les tests s'exécutent avec un `HOME` temporaire et des racines factices : ils ne touchent jamais le vrai `/etc`, de vrais périphériques de bloc, la vraie file de l'utilisateur ni ses identifiants.
- [ ] La suite complète de ce dépôt réussit en local. Collez la commande et la ligne de résumé :

```
<commande>
<résultat : N exécutés, 0 échecs>
```

- [ ] Tout ce qui échoue déjà sur un `main` propre est listé ici avec preuve, pas dissimulé.
- [ ] Pour les changements d'installateur, de démarrage, de mise à jour ou du système : je l'ai exécuté dans une VM (QEMU) et je décris ce que j'ai observé : ISO ou commit, firmware (UEFI/BIOS), système de fichiers, résultat.
- [ ] Je liste ce que je n'ai **pas** testé.

## Compatibilité

- [ ] Fonctionne pour chaque soleil touché par le changement. Les soleils basés sur Arch conservent l'**installation hors ligne** (rien de nécessaire n'est téléchargé pendant l'installation, sauf si le réseau existe et que l'installateur le préfère).
- [ ] Les dépendances sont déclarées « cette version ou supérieure » et détectées, pas codées en dur (pas de versions, noms ou chemins figés qui peuvent être déterminés).
- [ ] UEFI et BIOS, ext4 et Btrfs, chiffré et non chiffré : vérifié ou non concerné.
- [ ] La mise à jour d'une **installation existante** fonctionne (migration, fichiers de configuration, `.pacnew`) ; une installation neuve aussi.
- [ ] Soleils non Arch (bases NixOS, Gentoo, TempleOS) : le dépôt d'outils correspondant est mis à jour ou la différence est documentée (`docs/tools-matrix.md`).
- [ ] L'ordre des dépôts dans `pacman.conf` reste : core, extra, multilib, chaotic-aur, sunshine, puis les autres.
- [ ] Aucune régression sur Hyprland, Plasma, XFCE ou d'autres bureaux touchés par le changement (captures ci-dessous).

## Intégration avec la distribution et ses outils

- [ ] La définition du soleil (`pkgs/sunshine-starmap/flavors/*.json`), les modules/hooks de l'installateur, le catalogue d'applications (`catalogue.toml`) et la liste de paquets de l'ISO sont cohérents avec le changement.
- [ ] `sunshine-update`, `sunshine-doctor`, les points de restauration (instantanés), `bootguard` et `sunshine-repo` fonctionnent toujours ; le doctor signale les problèmes que ce changement peut causer.
- [ ] Politique d'empaquetage respectée : vrais noms en amont, version abaissée à n-1 lors de la reprise d'un paquet amont, pas de paquets enveloppes, les métapaquets ne contiennent que des paquets Sunshine, **un nouveau paquet a son propre dépôt**.
- [ ] Signature : cette PR ne signe ni ne publie rien ; aucune clé, jeton, mot de passe ni donnée personnelle dans les fichiers, journaux ou captures.
- [ ] Licence : code GPL-3.0-or-later (services réseau AGPL-3.0-or-later ; images sous la SunshineOS Image License). Le matériel tiers conserve la licence et la mention de son titulaire.
- [ ] Documentation mise à jour : README (anglais et ukrainien lorsque les deux existent), le centre de tâches dans `TODO/tasks/`, le site si le changement est visible par l'utilisateur.

## Commits

- [ ] Les messages de commit suivent `COMMIT_MESSAGE_GUIDELINES.md`.
- [ ] Les commits portent l'identité propre de l'auteur (utilisez l'adresse noreply de GitHub) ; aucune mention d'outil ou d'assistant.
- [ ] La PR est ciblée : pas de changements sans rapport.

## Captures d'écran / sortie

(Obligatoire pour tout ce qui est visible : pages de l'installateur, thèmes, fonds d'écran, bureaux, sortie du terminal.)

## Contexte supplémentaire

</details>
