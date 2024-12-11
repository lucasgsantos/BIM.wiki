1. Introduction<br><br>This project is part of our vision of the future, where technological advances aim to promote the safety, quality and performance of any production process. In this specific case, we focused on the need to improve the Manufacturing Industry, inspired by initiatives such as ISO, GMP, 5S, and based on the GNU proposal that promotes open-source projects.<br>Instead of focusing on selling licenses and consulting services, BIM is the opportunity to create a high-quality system for managing production processes, with the benefits of mass collaboration.<br>An open-source MES software provides not only the advantage that it can be improved by anyone, but also that it can be audited by anyone. Having all the evidence of testing and validation publicly available guarantees the safety and stability of the software.<br>It also allows anyone to contribute to its development while defining standards for structuring the production process using each person's particular experience in the industrial world.<br>Our dream is that BIM is not just a software but also an initiative to promote technological advances exclusively for the sake of the progress of the human race and not for financial interests.<br><br>
1. PROBLEM / OPPORTUNITY<br><br>There are numerous MES software on the market, but they are all maintained by private companies, which means that the industries that use them are always subject to the political and financial interests of the companies that own the software. This does not always involve improving the process, security or performance, but rather the model that will provide the best financial return.<br>When an industry uses software like this for some time, it becomes hostage to the software itself due to the great difficulty of migrating data to another solution. None of these companies facilitate the process of retiring or migrating data, making the change process as difficult as possible.<br>Each developer develops its own model, following a path that goes against standardization, discouraging integrations, which results in an intentionally inflexible product.<br>BIM is the opportunity to create something focused solely on progress, a solution without centralized control, encouraging collaboration and improvement.<br>Without the need to limit access to information, which is a consequence of intellectual property protection, BIM makes all its documentation, manuals, and support forums available, encouraging learning and the training of new professionals in the field.<br>Industry should be the means by which humanity improves its own living conditions and not just a vehicle for enrichment. Digitalization should be accessible and general process improvement brings only benefits for industry suply chain.<br><br>
1.  DETAILED PROPOSED SOLUTION<br>A MES software needs to have 3 basic components.
    - Master data, which are records such as Materials and Equipment.
    - The process/recipes designer, where the flow that must be executed during the production process is defined.
    - The control of execution orders by those involved in the production process, following the determined flow.<br><br>
1. SYSTEM OVERVIEW
    1.  MES modules
    - Procedure Management
        - Recipe Designing
    - Production Management
        - Order Execution
        - Batch Management
    - Resource Management
        - Unit Management
        - Equipment Management
    - Warehouse Management
        - Material Management
        - Zones/Location Management
        - Transport Execution

    1. Interfaces
![image](https://github.com/user-attachments/assets/1b09f9a7-8579-48a5-bbfa-e5fd2c7bd9d6)<br><br>
1. USE CASES & USE FUNCTIONS
    1. User Functions for Material Master Management

    | User Function ID | Description |
    |------------------|:------------|
    | UF_MM_UOMAdd | Add new UOM (Unit of Measure).|
    | UF_MM_UOMDel | Delete existing UOM (Unit of Measure).|
