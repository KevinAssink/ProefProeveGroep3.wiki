<h2>Defenition of Done</h2>

* **Developers**
    <ul>
      <li>Voor de implementatie worden mechanics & features nagekeken door de Lead. Als de Lead niet aanwezig is of zelf gecontroleerd moet worden, wijst hij iemand aan die dat nagaat.</li>
      <li>Elke mechanic & feature moet vrij zijn van Bugs en onnodige warnings.</li>
      <li>Er moeten geen lekken in zitten (Unity objecten die niet worden gebruikt destroyen) om performance te verbeteren.</li>
      <li>Tijdens development gebruik maken van “Debug.Logs” en na implementatie verwijderen.</li>
      <li>Feature moet in development scene en branch geimplementeerd zijn met alle feature’s waar hij samen mee werkt zonder errors of bugs</li>
      <li>Code moet voldoen aan de afgesproken code conventie</li>
    </ul>
* **Artists**
    <ul>
      <li>Moet de huidige stijl volgen.</li>
      <li>Moet voldoen aan de polygon count eisen.</li>
      <li>Moet een getextured model zijn.</li>
      <li>Moet vrij zijn van Ngons en triangle’s</li>
      <li>Als het object animaties moet hebben dan moeten die af zijn.</li>
      <li>Er moet een prefab per model zijn.</li>
      <li>Moet de juiste formaat zijn.(UI)</li>
      <li>De knoppen hebben een idle en een active versie.(UI)</li>
    </ul>

<h2>GitFlow</h2>

* **Commits:** Short clear name. Description in detail; Changed, Added, Removed, Fixed. Feature clearly explained in initial commit to branch. 

* **Pull Requests:** To merge features, create a pull request and have it checked by the Lead-Developer(Lead-Developer asks approval on his features with other available developer). Immediately implement new features in Develop after merging. If rejected, the pull request must be checked again at: Name, Description, Errors, Merge Conflicts, etc. 

* **Done & Implemented:** As soon as a new feature is ready(according to the DOD). Immediately add functional designs, technical designs and code to your "own work tab" in GitHub.

* **SceneManagement:** **Master:** End Scene with all mechanics completed and tested, **Develop:** For implementing features and mechanics together. Testing is also done in this scene, Clear name for the scene of each new feature. In this scene the new feature is created.

* **Branches:** Each feature new branch; feature/swiping. Features have clear and short names, explanation about feature is indicated in Functional 
Design, Technical Design or Commits on GitHub. **Develop:** WITH LEAD-DEVELOPER PERMISSIONS. Create and discuss a pull request. Implement and test with other features. **Master:** At the end of each sprint everything is pushed without errors and bugs. This is the final product!

***

<h2>Code Conventions</h2>

* .......

***

<h2>Naming Conventions</h2>

* .......

***

<h2>Versions & Programs</h2>

* **Unity:** 2022.3.19f1
* **Blender**
* **Maya**
* **Substans Painter**