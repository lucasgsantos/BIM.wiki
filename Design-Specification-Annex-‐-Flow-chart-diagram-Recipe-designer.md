1. Introduction<br><br>For some specific use case as example Pharma Industries, it is also necessary to use a Electronic Batch Record where every instruction specified in a Recipe needs to be executed following a precise flow. To make this possible an additional module should provide a option to design Recipes using a Flow Chart Diagram Designer<br><br>
1. USE CASES & USE FUNCTIONS
    1. User Functions for Procedure Management

    | User Function ID | Description |
    |------------------|:------------|
    | UF_PRC_RecipeDesignAddElement | By clicking with the right button in the canvas it is possible to add a Recipe Element (e.g. Decision).|
    | UF_PRC_RecipeDesignAddPipe | By selecting an origin element and right-clicking a target element is possible to add connection pipe.|
    | UF_PRC_RecipeDesignDeleteElement | By clicking with the right button and select the option "Delete element" it is possible to delete Recipe.|
    | UF_PRC_RecipeDesignDeleteElementOutput | By clicking with the right button and select the option "Delete output" it is possible to delete all the pipes connected to the selected element.|
    | UF_PRC_RecipeSave | Is possible to save the Recipe using the Menu "File -> Save" and defining a name for the Recipe.|
    | UF_PRC_RecipeLoad | Is possible to load a previously saved Recipe using the Menu "File -> Load" and selecting a previously saved Recipe.|
1. Test Markdown