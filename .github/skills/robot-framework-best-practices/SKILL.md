---
name: robot-framework-best-practices
description: 'Bonnes pratiques officielles Robot Framework (User Guide v7+). Utiliser quand : écrire des tests .robot, créer des keywords, structurer un projet RF, écrire des fichiers ressources, configurer SeleniumLibrary, utiliser BDD ou data-driven, revoir/auditer des fichiers Robot Framework.'
argument-hint: Question ou tâche Robot Framework — ex. "écris un test BDD pour le login", "crée un fichier ressource", "comment structurer mon projet RF ?"
---

# Robot Framework Best Practices

> Sources officielles :
> - User Guide : https://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html
> - Style Guide communautaire : https://docs.robotframework.org/docs/style_guide

---

## 1. Style de Code (Section 2.1.6 du User Guide officiel)

### Indentation et séparation
- **4 espaces d'indentation** (standard)
- **4 espaces de séparation** entre keywords et arguments, settings et leurs valeurs
- Utiliser plus de 4 espaces quand l'alignement améliore la lisibilité (ex: section Variables)

### Variables
- **Variables globales** : majuscules → `${EXAMPLE}`, `${BASE_URL}`
- **Variables locales** : minuscules → `${example}`, `${response}`
- Cohérence dans tout le fichier et le projet

### Capitalisation des Keywords
- Utiliser le **Title Case** pour les noms de keywords : `Log Into System As Admin`
- Le style doit être homogène dans tout le projet
- Outils recommandés : **Robocop** (linter) et **Robotidy** (formatter)

---

## 2. Structure des Fichiers de Test

### Extensions recommandées
- **`.robot`** — fichiers de suites de tests (standard)
- **`.resource`** — fichiers de ressources (recommandé, peut devenir obligatoire)
- **UTF-8** obligatoire pour les fichiers contenant des caractères non-ASCII

### Sections dans un fichier
```
*** Settings ***     → imports (Library, Resource, Variables), métadonnées
*** Variables ***    → définition de variables réutilisables
*** Test Cases ***   → cas de tests
*** Keywords ***     → keywords utilisateur réutilisables
*** Comments ***     → données ignorées à l'exécution
```

### Organisation des test suites (Section 2.4)
- Regrouper les tests liés dans le même fichier
- **Recommandé : moins de 10 tests par fichier** (sauf data-driven)
- Nommer les répertoires et fichiers de façon descriptive (ils deviennent les noms des suites)

---

## 3. Création de Tests (Section 2.2)

### Styles de test recommandés

**Keyword-driven (recommandé pour les flux métier) :**
```robot
*** Test Cases ***
Valid Login
    Open Login Page
    Input Username    demo
    Input Password    demo
    Submit Credentials
    Welcome Page Should Be Open
```

**Behavior-driven (BDD / ATDD) :**
```robot
*** Test Cases ***
Valid Login
    Given login page is open
    When valid username and password are inserted
    And credentials are submitted
    Then welcome page should be open
```
- Les préfixes `Given`, `When`, `Then`, `And`, `But` sont ignorés lors de la résolution des keywords.
- Permet d'écrire des tests lisibles par des non-techniciens.

**Data-driven (pour tester différentes entrées) :**
```robot
*** Test Cases ***
Invalid Password
    [Template]    Login with invalid credentials should fail
    invalid          ${VALID PASSWORD}
    ${VALID USER}    invalid
    ${EMPTY}         ${VALID PASSWORD}
```

### Documentation des tests
- Ajouter `[Documentation]` pour décrire le but du test
- La première ligne est le résumé utilisé dans les logs et rapports
- Utiliser des variables dans la doc pour la rendre dynamique

### Tags
- Utiliser `Test Tags` dans la section Settings pour les tags communs
- Tags au niveau test avec `[Tags]` pour les tags spécifiques
- Tags réservés : `robot:skip`, `robot:exit-on-failure`, `robot:skip-on-failure`

---

## 4. Setup et Teardown (Section 2.2.6)

```robot
*** Settings ***
Suite Setup       Open Browser    ${URL}    chrome
Suite Teardown    Close Browser

Test Setup        Navigate To Home Page
Test Teardown     Capture Page Screenshot On Failure
```

- **Suite Setup/Teardown** : exécuté une fois au début/fin de la suite
- **Test Setup/Teardown** : exécuté avant/après chaque test
- Le teardown est toujours exécuté, même si le test échoue → idéal pour le nettoyage

---

## 5. Keywords Utilisateur (Section 2.7)

### Bonnes pratiques
- Créer des keywords réutilisables pour éviter la duplication de code
- Nommer les keywords de façon descriptive : `Login As Admin User`, `Verify Dashboard Is Loaded`
- Documenter chaque keyword avec `[Documentation]`
- Utiliser `[Arguments]` pour les paramètres
- Utiliser des **noms en minuscules avec underscores** pour les arguments : `${user_name}`, `${expected_value}`

### Exemple de keyword bien structuré
```robot
*** Keywords ***
Login With Valid Credentials
    [Documentation]    Logs in using valid username and password.
    [Arguments]    ${username}    ${password}
    Input Text    id=user_name    ${username}
    Input Password    id=password    ${password}
    Click Button    id=sign_in
    Wait Until Element Is Visible    css=.welcome-message
```

### RETURN statement (recommandé depuis RF 5+)
```robot
Get Element Count
    [Arguments]    ${locator}
    ${elements}=    Get WebElements    ${locator}
    ${count}=    Get Length    ${elements}
    RETURN    ${count}
```

---

## 6. Fichiers de Ressources (Section 2.8)

- Centraliser les keywords communs dans des fichiers `.resource`
- Centraliser les variables dans des fichiers Variables ou dans les fichiers `.resource`
- Importer avec :
```robot
*** Settings ***
Resource    keywords/common.resource
Resource    pages/login_page.resource
Variables   config/variables.py
```

---

## 7. Variables (Section 2.6)

### Bonnes pratiques
- **Variables globales** en majuscules : `${BASE_URL}`, `${BROWSER}`, `${TIMEOUT}`
- **Variables locales** en minuscules : `${response}`, `${element}`
- Utiliser `${EMPTY}` au lieu de `\` pour les valeurs vides
- Utiliser `${SPACE}` au lieu de `\ ` pour les espaces

### Types de variables
```robot
${SCALAR}       # Variable scalaire
@{LIST}         # Variable liste
&{DICT}         # Variable dictionnaire
%{ENV_VAR}      # Variable d'environnement
```

---

## 8. Gestion des Erreurs (Section 2.9.5 — TRY/EXCEPT)

```robot
*** Test Cases ***
Handle Login Error
    TRY
        Login With Credentials    ${USER}    ${PASS}
    EXCEPT    Invalid credentials
        Log    Login failed as expected
    ELSE
        Log    Login succeeded
    FINALLY
        Capture Page Screenshot
    END
```

---

## 9. Structure de Projet Recommandée

```
project/
├── tests/
│   ├── login_tests.robot
│   ├── checkout_tests.robot
│   └── ...
├── resources/
│   ├── common.resource
│   ├── pages/
│   │   ├── login_page.resource
│   │   └── dashboard_page.resource
│   └── keywords/
│       └── api_keywords.resource
├── variables/
│   ├── dev.py
│   └── prod.py
└── results/
    ├── output.xml
    ├── log.html
    └── report.html
```

---

## 10. Exécution et Ligne de Commande (Section 3.1)

```bash
# Exécution standard
robot tests/

# Avec options
robot --variable BROWSER:chrome --outputdir results tests/

# Filtrer par tags
robot --include smoke --exclude skip tests/

# Paralléliser (avec pabot)
pabot --processes 4 tests/

# Dry run (validation de syntaxe)
robot --dryrun tests/

# Randomiser l'ordre
robot --randomize all tests/
```

---

## 11. Rapports et Logs

- **output.xml** : données brutes machine-readable
- **log.html** : log détaillé, idéal pour le débogage
- **report.html** : rapport de synthèse

Niveaux de log : `TRACE` → `DEBUG` → `INFO` (défaut) → `WARN` → `ERROR`

---

## 12. Outils de la Communauté

| Outil | Rôle |
|---|---|
| **Robocop** | Linter Robot Framework (https://robocop.readthedocs.io/) |
| **Robotidy** | Formatter automatique (https://robotidy.readthedocs.io/) |
| **SeleniumLibrary** | Bibliothèque web officielle |
| **pabot** | Exécution parallèle de tests Robot Framework |
| **Libdoc** | Génération de doc pour les librairies |

---

## 13. Pratiques à Éviter

- ❌ Ne pas utiliser `Force Tags` ou `Default Tags` (dépréciés depuis RF 6.0, utiliser `Test Tags`)
- ❌ Ne pas utiliser `Run Keyword If` — utiliser la syntaxe native `IF/ELSE`
- ❌ Ne pas mettre toute la logique dans les cas de test — extraire des keywords
- ❌ Ne pas utiliser des localisateurs fragiles (XPath absolu) avec SeleniumLibrary
- ❌ Ne pas partager des variables globales mutables entre tests

---

## 14. Références Officielles

- User Guide complet : https://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html
- Style Guide communautaire : https://docs.robotframework.org/docs/style_guide
- SeleniumLibrary : https://robotframework.org/SeleniumLibrary/SeleniumLibrary.html
- Robocop (linter) : https://robocop.readthedocs.io/
- Robotidy (formatter) : https://robotidy.readthedocs.io/
- Bibliothèques standard : https://robotframework.org/robotframework/latest/libraries/BuiltIn.html
