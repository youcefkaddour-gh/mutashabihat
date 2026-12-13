# ضبط متشابهات القرآن — Mutashabihat

Application web pour **repérer, comparer et mémoriser les versets similaires (mutashabihat) du Coran**.

**Application en ligne :** https://youcefkaddour-gh.github.io/mutashabihat/

> Projet personnel de test. Les règles de mémorisation proposées sont générées automatiquement et servent d'aide : elles sont à valider avec un enseignant qualifié (شيخ متقن).

---

## Ce que fait l'application

| Fonction | Description |
|---|---|
| **Index par sourate** | 114 sourates. Pour chacune, une carte de ses versets : en doré, ceux qui ont un passage similaire ; en rouge, ceux qui en ont beaucoup. |
| **Comparaison d'un verset** | Les versets similaires sont affichés côte à côte. Seul le **point de divergence est en rouge**, et le début du verset suivant et la fin du précédent sont rappelés en contexte. |
| **Liens entre passages** | Chaque référence est cliquable. Une étiquette dorée signale un passage similaire dans la **même sourate**. |
| **Recherche par mot ou par phrase** | La recherche ignore les voyelles et les variantes d'écriture. Un **arbre des variantes** montre comment la phrase se poursuit selon chaque passage. |
| **Règle de mémorisation proposée** | Pour chaque verset : nombre d'occurrences, occurrence qui fait exception, point de divergence, liste de toutes les différences, ordre alphabétique, lien avec une lettre du nom de la sourate, acronyme, mecquoise ou médinoise. |
| **Mode test** | Cache les différences ; un clic les révèle une à une. |
| **Ma liste** | Les versets difficiles qu'on a marqués, enregistrés dans le navigateur. |
| **Règles des mémorisateurs** | 12 méthodes pratiques avec exemples vérifiés, les ouvrages de référence et une méthode en 4 étapes. |

## Exemple

Les versets **البقرة 49**, **الأعراف 141** et **إبراهيم 6** sont presque identiques :

- البقرة : « يُذَبِّحُونَ أَبْنَاءَكُمْ »
- الأعراف : « يُقَتِّلُونَ أَبْنَاءَكُمْ »
- إبراهيم : « **وَ**يُذَبِّحُونَ أَبْنَاءَكُمْ », avec un و, car ce verset énumère les bienfaits : « اذكروا نعمة الله عليكم ».

L'application affiche ces trois versets ensemble et ne colore que les mots qui diffèrent.

## Chiffres clés

- **2 270** versets ont au moins un passage similaire.
- **3 668** liens entre deux passages.
- **430 Ko** : l'application tient dans un seul fichier, texte du Coran compris.

## Fonctionnement technique

- Un seul fichier, `index.html` : interface, texte coranique et données compressées. Il n'y a ni serveur ni base de données ; tout s'exécute dans le navigateur.
- Une fois la page chargée, l'application fonctionne **hors ligne**. Seules les polices arabes (Google Fonts) se chargent depuis Internet. Sans connexion, le navigateur utilise ses propres polices.
- L'hébergement est assuré par **GitHub Pages** : chaque modification de `index.html` est publiée en 1 à 2 minutes, à la même adresse.

## Mettre à jour le site

1. Dans le dépôt : **Add file → Upload files**, puis déposer le nouveau `index.html`.
2. Cliquer sur **Commit changes**.
3. Attendre 1 à 2 minutes, puis recharger la page (Ctrl+F5).

Réglage GitHub Pages, à faire une seule fois : **Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save**. Le dépôt doit être **public**.

## Sources des données

- **Texte coranique** : rasm uthmani, projet [Tanzil](https://tanzil.net), via le paquet [quran-json](https://github.com/risan/quran-json).
- **Liste des mutashabihat** : [Waqar144/Quran_Mutashabihat_Data](https://github.com/Waqar144/Quran_Mutashabihat_Data), d'après les travaux de Qari Idrees Al-Asim (licence CC0).
- **Similarités supplémentaires** : calculées automatiquement par comparaison des mots du texte. Elles portent l'étiquette « تشابه نصي ».

## Références classiques sur les mutashabihat

- *متشابه القرآن* — al-Kisa'i (m. 189 H)
- *درة التنزيل وغرة التأويل* — al-Khatib al-Iskafi (m. 420 H)
- *البرهان في توجيه متشابه القرآن* — al-Kirmani (m. vers 505 H)
- *هداية المرتاب* — 'Alam al-Din al-Sakhawi (m. 643 H)
- *ملاك التأويل* — Ibn al-Zubayr al-Gharnati (m. 708 H)
- *كشف المعاني* — Ibn Jama'a (m. 733 H)
- *فتح الرحمن بكشف ما يلتبس في القرآن* — Zakariyya al-Ansari (m. 926 H)
