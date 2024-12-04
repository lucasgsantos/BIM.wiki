1. Introduction<br><br>This project is part of our vision of the future, where technological advances aim to promote the safety, quality and performance of any production process. In this specific case, we focused on the need to improve the Manufacturing Industry, inspired by initiatives such as ISO, GMP, 5S, and based on the GNU proposal that promotes open-source projects.<br>Instead of focusing on selling licenses and consulting services, BIM is the opportunity to create a high-quality system for managing production processes, with the benefits of mass collaboration.<br>An open-source MES software provides not only the advantage that it can be improved by anyone, but also that it can be audited by anyone. Having all the evidence of testing and validation publicly available guarantees the safety and stability of the software.<br>It also allows anyone to contribute to its development while defining standards for structuring the production process using each person's particular experience in the industrial world.<br>Our dream is that BIM is not just a software but also an initiative to promote technological advances exclusively for the sake of the progress of the human race and not for financial interests.<br><br>
1. PROBLEM / OPPORTUNITY<br><br>There are numerous MES software on the market, but they are all maintained by private companies, which means that the industries that use them are always subject to the political and financial interests of the companies that own the software. This does not always involve improving the process, security or performance, but rather the model that will provide the best financial return.<br>When an industry uses software like this for some time, it becomes hostage to the software itself due to the great difficulty of migrating data to another solution. None of these companies facilitate the process of retiring or migrating data, making the change process as difficult as possible.<br>Each developer develops its own model, following a path that goes against standardization, discouraging integrations, which results in an intentionally inflexible product.<br>BIM is the opportunity to create something focused solely on progress, a solution without centralized control, encouraging collaboration and improvement.<br>Without the need to limit access to information, which is a consequence of intellectual property protection, BIM makes all its documentation, manuals, and support forums available, encouraging learning and the training of new professionals in the field.<br>Industry should be the means by which humanity improves its own living conditions and not just a vehicle for enrichment. Digitalization should be accessible and general process improvement brings only benefits for industry suply chain.<br><br>
1.  DETAILED PROPOSED SOLUTION<br>A MES software needs to have 3 basic components.<br>
1. *Master data, which are records such as Materials and Equipment.<br>
1. *The process/recipes designer, where the flow that must be executed during the production process is defined.<br>
1. *The control of execution orders by those involved in the production process, following the determined flow.<br><br>
1. SYSTEM OVERVIEW
1. *Procedure Management
1. **Recipe Designing
1. *Production Management
1. **Order Execution
1. **Batch Management
1. *Resource Management
1. **Unit Management
1. **Equipment Management
1. *Warehouse Management
1. *Material Management
1. **Zones/Location Management
1. **Transport Execution
1. *Interfaces
![image](https://github.com/user-attachments/assets/1b09f9a7-8579-48a5-bbfa-e5fd2c7bd9d6)

[[https://private-user-images.githubusercontent.com/5175889/392429979-1b09f9a7-8579-48a5-bbfa-e5fd2c7bd9d6.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzMzMjI3NjUsIm5iZiI6MTczMzMyMjQ2NSwicGF0aCI6Ii81MTc1ODg5LzM5MjQyOTk3OS0xYjA5ZjlhNy04NTc5LTQ4YTUtYmJmYS1lNWZkMmM3YmQ5ZDYucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI0MTIwNCUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNDEyMDRUMTQyNzQ1WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9M2RlMjRkNDYxOWIzZGZkMTRmMDUwZDBmNTliYjkwZjcwN2FkNWEwY2Y5OWZkOTkwMzc5M2UxOWZmOWEwN2Y0YyZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QifQ.LEBI0ZllnVEVE3MSMoC6oZxwDVcecvqUON5iUJ079T8|Interfaces]]


1.  5. USE CASES & USE FUNCTIONS
1. 1.  User Function - Procedure Management

{| class="wikitable"
|-
! User Function ID !! Description
|-
| UF_PRC_RecipeDesignAddElement || By clicking with the right button in the canvas it is possible to add a Recipe Element (e.g. Decision)
|-
| UF_PRC_RecipeDesignAddPipe || By selecting an origin element and right-clicking a target element is possible to add connection pipe 
|-
| UF_PRC_RecipeDesignDeleteElement || By clicking with the right button and select the option "Delete element" it is possible to delete Recipe 
|-
| UF_PRC_RecipeDesignDeleteElementOutput || By clicking with the right button and select the option "Delete output" it is possible to delete all the pipes connected to the selected element 
|-
| UF_PRC_RecipeSave || Is possible to save the Recipe using the Menu "File -> Save" and defining a name for the Recipe.
|-
| UF_PRC_RecipeLoad || Is possible to load a previously saved Recipe using the Menu "File -> Load" and selecting a previously saved Recipe.
|}
