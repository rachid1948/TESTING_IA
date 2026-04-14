---
name: selenium-best-practices
description: 'Bonnes pratiques officielles Selenium (selenium.dev). Utiliser quand : écrire des tests Selenium, créer un Page Object Model, choisir un localisateur, déboguer un test flaky, structurer un projet de tests web avec Python ou Java.'
argument-hint: Question ou tâche Selenium — ex. "crée un POM pour la page login", "quel localisateur utiliser ?", "pourquoi mon test est flaky ?"
---

# Selenium Best Practices

> Source officielle : https://www.selenium.dev/documentation/test_practices/

---

## 1. Comportements Encouragés (Encouraged Behaviors)

### 1.1 Page Object Models (POM)

Le **Page Object Model** est le design pattern le plus recommandé en automatisation avec Selenium.

**Principes clés :**
- Un Page Object est une classe orientée objet représentant une page (ou section) de l'application.
- Les tests interagissent avec les pages uniquement via les méthodes du Page Object.
- Si l'UI change, seul le Page Object est modifié — pas les tests.
- **Ne jamais faire d'assertions dans un Page Object** (sauf vérifier que la page est bien chargée lors de l'instanciation).
- Les méthodes du Page Object retournent d'autres Page Objects, Page Component Objects ou `this` (fluent syntax).

**Règles de base :**
- Les méthodes publiques représentent les services offerts par la page.
- Ne pas exposer les éléments internes (`WebElement`) au test directement.
- Un seul endroit possède la connaissance de la structure HTML d'une page.

**Page Component Objects :**
- Pour les pages complexes avec des composants réutilisables (ex : liste de produits), créer des *Page Component Objects*.
- Un Page Object HAS-A une liste de Page Component Objects (composition).

**Résumé :**
- Les méthodes publiques = services de la page
- Ne pas exposer les détails internes
- Généralement pas d'assertions dans le PO
- Méthodes retournent d'autres Page Objects / Component Objects
- Ne représente pas forcément une page entière
- Résultats différents pour une même action = méthodes séparées

---

### 1.2 Domain Specific Language (DSL)

Créer une API lisible orientée métier masquant la complexité technique de Selenium.

---

### 1.3 Génération de l'état applicatif

Utiliser des APIs ou actions programmatiques pour préparer l'état de l'application plutôt que de naviguer via l'UI à chaque test.

---

### 1.4 Mocker les services externes

Isoler les tests des services tiers non fiables pour des tests plus stables et rapides.

---

### 1.5 Rapports améliorés

Générer des logs et rapports détaillés pour faciliter le débogage.

---

### 1.6 Éviter le partage d'état (Avoid Sharing State)

- Chaque test doit être **indépendant** — ne jamais dépendre de l'ordre d'exécution.
- Éviter les variables globales ou partagées entre tests.

---

### 1.7 Indépendance des tests (Test Independency)

- Chaque test doit pouvoir s'exécuter seul et réussir ou échouer indépendamment.
- Un test ne doit pas dépendre du résultat d'un autre test.

---

### 1.8 Conseils sur les Localisateurs (Locators)

**Ordre de préférence des localisateurs (du plus au moins recommandé) :**

1. **`By.id`** — Préféré si l'ID est disponible, unique et prévisible. Très rapide.
2. **CSS Selector** — Recommandé quand les IDs ne sont pas disponibles. Performant et lisible.
3. **XPath** — Flexible mais complexe à déboguer. Plus lent (non optimisé par les navigateurs).
4. **`linkText` / `partialLinkText`** — Uniquement pour les éléments `<a>`. À éviter si possible.
5. **`tagName`** — Dangereux : souvent plusieurs éléments du même tag sur la page.

**Règles :**
- Garder les localisateurs **compacts et lisibles**.
- Limiter la traversée du DOM (opération coûteuse).
- Plus le scope de recherche est restreint, mieux c'est.
- Centraliser les localisateurs dans les Page Objects (un seul endroit).

---

### 1.9 Utiliser une API Fluent (Fluent API)

Chaîner les appels de méthodes pour une écriture plus lisible et naturelle.

---

### 1.10 Un navigateur frais par test (Fresh Browser Per Test)

- Créer une nouvelle instance de navigateur pour chaque test.
- Évite la contamination d'état entre les tests.
- Garantit l'isolation et la reproductibilité.

---

## 2. Comportements Déconseillés (Discouraged Behaviors)

### 2.1 CAPTCHAs

Ne pas automatiser les CAPTCHAs — ils sont conçus pour bloquer les robots. Utiliser un environnement de test sans CAPTCHA.

### 2.2 Téléchargements de fichiers

Éviter de tester les téléchargements via Selenium. Utiliser des APIs directement.

### 2.3 Codes de réponse HTTP

Selenium ne permet pas de lire nativement les codes HTTP. Utiliser un proxy ou un outil dédié.

### 2.4 Connexions Gmail / Email / Facebook

Ne pas automatiser des connexions sur des systèmes tiers (Gmail, Facebook, etc.) — cela va à l'encontre des CGU et est non fiable.

### 2.5 Dépendance entre tests (Test Dependency)

Éviter que les tests dépendent les uns des autres. Chaque test doit être autonome.

### 2.6 Tests de performance

Selenium n'est pas un outil de performance. Utiliser JMeter, Gatling, k6, etc.

### 2.7 Exploration de liens (Link Spidering)

Ne pas utiliser Selenium pour crawler tous les liens d'un site.

### 2.8 Authentification à deux facteurs (2FA)

Éviter d'automatiser le 2FA via Selenium. Utiliser des jetons de test ou désactiver le 2FA en environnement de test.

---

## 3. Bonnes Pratiques Générales

| Pratique | Description |
|---|---|
| **Waits explicites** | Utiliser `WebDriverWait` + `ExpectedConditions` — jamais `Thread.sleep()` fixe |
| **Headless si possible** | Pour accélérer les tests en CI/CD |
| **JS click en dernier recours** | `execute_script("arguments[0].click()", element)` si le click natif échoue (ex: SauceDemo) |
| **Fermer le driver en teardown** | Toujours appeler `driver.quit()` après les tests |
| **Ne pas utiliser XPath absolu** | Fragile lors des changements de DOM |
| **Éviter les `time.sleep()`** | Utiliser les waits implicites/explicites |
| **Isoler les credentials** | Ne jamais hardcoder login/password dans le code de test |

---

## 4. Références Officielles

- Test Practices : https://www.selenium.dev/documentation/test_practices/
- Page Object Models : https://www.selenium.dev/documentation/test_practices/encouraged/page_object_models/
- Locators : https://www.selenium.dev/documentation/test_practices/encouraged/locators/
- Encouraged : https://www.selenium.dev/documentation/test_practices/encouraged/
- Discouraged : https://www.selenium.dev/documentation/test_practices/discouraged/
- WebDriver (Python) : https://www.selenium.dev/documentation/webdriver/
