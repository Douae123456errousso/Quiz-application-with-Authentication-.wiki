<html>
<body>
<!--StartFragment--><h1 data-start="347" data-end="409" class=""> Cahier des charges — Quiz Application with Authentication</h1>
<h2 data-start="411" data-end="438" class="">📄 Description du projet</h2>
<p data-start="440" data-end="653" class="">Ce projet est une application web de quiz avec système d’authentification.<br data-start="514" data-end="517">
L'objectif principal est de permettre aux utilisateurs de s'inscrire, se connecter, participer à des quiz et visualiser leurs résultats.</p>
<hr data-start="655" data-end="658" class="">
<h2 data-start="660" data-end="675" class=""> Objectifs</h2>
<ul data-start="677" data-end="970">
<li data-start="677" data-end="748" class="">
<p data-start="679" data-end="748" class="">Permettre aux utilisateurs de s’authentifier (connexion/inscription).</p>
</li>
<li data-start="749" data-end="809" class="">
<p data-start="751" data-end="809" class="">Proposer différents quiz avec questions à choix multiples.</p>
</li>
<li data-start="810" data-end="867" class="">
<p data-start="812" data-end="867" class="">Enregistrer et afficher les résultats de l’utilisateur.</p>
</li>
<li data-start="868" data-end="915" class="">
<p data-start="870" data-end="915" class="">Assurer la sécurité des données utilisateurs.</p>
</li>
<li data-start="916" data-end="970" class="">
<p data-start="918" data-end="970" class="">Avoir une interface claire, intuitive et responsive.</p>
</li>
</ul>
<hr data-start="972" data-end="975" class="">
<h2 data-start="977" data-end="999" class=""> Acteurs et rôles</h2>
<div class="group pointer-events-none relative flex justify-center *:pointer-events-auto"><span class="pointer-events-none absolute start-full top-4 z-10 hidden h-full w-fit ps-2 md:block" data-state="closed"><button class="hover:bg-token-main-surface-secondary text-token-text-secondary pointer-events-auto rounded-lg px-1 py-1 opacity-0 transition-opacity duration-200 group-focus-within:opacity-100 group-hover:opacity-100"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span><div class="tableContainer horzScrollShadows relative">
<table border="1" cellspacing="0" cellpadding="8">
  <thead>
    <tr>
      <th>Acteur</th>
      <th>Rôle</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Utilisateur</td>
      <td>S'inscrit, se connecte, participe à des quiz, consulte ses résultats</td>
    </tr>
    <tr>
      <td>Administrateur (optionnel)</td>
      <td>Gère les questions, les utilisateurs et les scores (fonctionnalité future)</td>
    </tr>
    <tr>
      <td>Développeur</td>
      <td>Développe l’application, corrige les bugs, met à jour le code</td>
    </tr>
  </tbody>
</table>

</div></div>
<hr data-start="1487" data-end="1490" class="">
<h2 data-start="1492" data-end="1521" class=""> Exigences fonctionnelles</h2>
<ul class="contains-task-list" data-start="1523" data-end="1826">
<li data-start="1523" data-end="1569" class="">
<p data-start="1529" data-end="1569" class=""><input disabled="" type="checkbox"> Inscription avec e-mail et mot de passe.</p>
</li>
<li data-start="1570" data-end="1621" class="">
<p data-start="1576" data-end="1621" class=""><input disabled="" type="checkbox"> Connexion avec vérification des identifiants.</p>
</li>
<li data-start="1622" data-end="1650" class="">
<p data-start="1628" data-end="1650" class=""><input disabled="" type="checkbox"> Déconnexion sécurisée.</p>
</li>
<li data-start="1651" data-end="1699" class="">
<p data-start="1657" data-end="1699" class=""><input disabled="" type="checkbox"> Interface utilisateur pour lancer un quiz.</p>
</li>
<li data-start="1700" data-end="1751" class="">
<p data-start="1706" data-end="1751" class=""><input disabled="" type="checkbox"> Affichage des questions avec plusieurs choix.</p>
</li>
<li data-start="1752" data-end="1791" class="">
<p data-start="1758" data-end="1791" class=""><input disabled="" type="checkbox"> Calcul du score à la fin du quiz.</p>
</li>
<li data-start="1792" data-end="1826" class="">
<p data-start="1798" data-end="1826" class=""><input disabled="" type="checkbox"> Affichage du résultat final.</p>
</li>
</ul>
<hr data-start="1828" data-end="1831" class="">
<h2 data-start="1833" data-end="1866" class=""> Exigences non fonctionnelles</h2>
<ul data-start="1868" data-end="2193">
<li data-start="1868" data-end="1926" class="">
<p data-start="1870" data-end="1926" class="">Interface responsive (utilisable sur mobile et desktop).</p>
</li>
<li data-start="1927" data-end="1990" class="">
<p data-start="1929" data-end="1990" class="">Sécurité des mots de passe (hashés, jamais stockés en clair).</p>
</li>
<li data-start="1991" data-end="2072" class="">
<p data-start="1993" data-end="2072" class="">Gestion des erreurs utilisateur (mauvais mot de passe, champs manquants, etc.).</p>
</li>
<li data-start="2073" data-end="2126" class="">
<p data-start="2075" data-end="2126" class="">Rapidité d'exécution (chargement fluide des pages).</p>
</li>
<li data-start="2127" data-end="2193" class="">
<p data-start="2129" data-end="2193" class="">Organisation du code selon une architecture MVC (si applicable).</p>
</li>
</ul>
<hr data-start="2195" data-end="2198" class="">
<h2 data-start="2200" data-end="2255" class=""> Plan de gestion des versions et des branches Git</h2>
<ul data-start="2257" data-end="2726">
<li data-start="2257" data-end="2334" class="">
<p data-start="2259" data-end="2289" class=""><strong data-start="2259" data-end="2280">Branch principale</strong> : <code data-start="2283" data-end="2289">main</code></p>
<ul data-start="2292" data-end="2334">
<li data-start="2292" data-end="2334" class="">
<p data-start="2294" data-end="2334" class="">Contient les versions stables du projet.</p>
</li>
</ul>
</li>
<li data-start="2335" data-end="2547" class="">
<p data-start="2337" data-end="2363" class=""><strong data-start="2337" data-end="2361">Branches secondaires</strong> :</p>
<ul data-start="2366" data-end="2547">
<li data-start="2366" data-end="2401" class="">
<p data-start="2368" data-end="2401" class=""><code data-start="2368" data-end="2373">dev</code> : branche de développement.</p>
</li>
<li data-start="2404" data-end="2500" class="">
<p data-start="2406" data-end="2500" class=""><code data-start="2406" data-end="2419">feature/xxx</code> : pour les nouvelles fonctionnalités (ex. <code data-start="2462" data-end="2477">feature/login</code>, <code data-start="2479" data-end="2498">feature/quiz-page</code>).</p>
</li>
<li data-start="2503" data-end="2547" class="">
<p data-start="2505" data-end="2547" class=""><code data-start="2505" data-end="2517">bugfix/xxx</code> : pour la correction de bugs.</p>
</li>
</ul>
</li>
<li data-start="2548" data-end="2726" class="">
<p data-start="2550" data-end="2575" class=""><strong data-start="2550" data-end="2573">Workflow recommandé</strong> :</p>
<ul data-start="2578" data-end="2726">
<li data-start="2578" data-end="2608" class="">
<p data-start="2580" data-end="2608" class="">Créer une branche <code data-start="2598" data-end="2607">feature</code>.</p>
</li>
<li data-start="2611" data-end="2645" class="">
<p data-start="2613" data-end="2645" class="">Développer et tester localement.</p>
</li>
<li data-start="2648" data-end="2685" class="">
<p data-start="2650" data-end="2685" class="">Faire un <em data-start="2659" data-end="2673">pull request</em> vers <code data-start="2679" data-end="2684">dev</code>.</p>
</li>
<li data-start="2688" data-end="2726" class="">
<p data-start="2690" data-end="2726" class="">Fusion dans <code data-start="2702" data-end="2708">main</code> après validation.</p></li></ul></li></ul><!--EndFragment-->
</body>
</html>
