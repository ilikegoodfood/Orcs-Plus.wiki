# Integration
This page contains information and sample code for ensuring that your mod, be it dependent on Orcs Plus or not, takes account of and interacts with Orcs Plus' override features. These features will not operate correctly without these intergrations.

## Finding a Mod
In order to operate on Orcs Plus, you will first need to find the mod at runtime. The Community Library's Integration page has a tutorial on how to do this: https://github.com/ilikegoodfood/CommunityLib/wiki/Integration#finding-a-mod

## Orc Waystation Registration
Waystations were developed as a means of preventing orc hordes form getting geographically boxed in by single tile settlements, such as Witched Covens and Natural Wonders. Which settlements orcs can build a waystaion in is strictly controlled through the use of a settlement type whitelist and a subsettlement type blacklist.

The data is stored in a `Dictionary<Type, HashSet<Type>>`. The Key is the exact type of the settlement that they can build a waystation in (they will not overrite subtypes unless they are also registered), and the Value is a collection (HashSet) of Subsettlement Types that will block construction.

Whenever a mod adds a new settlement type to the game that they believe orcs should be able to build a waystation in, or adds a new subsettlement that they believe should prevent orcs from buyilding a waystation in that settlement type, such as a new ruin type, the mod must register this settlemnt type to Orcs Plus in its `getModKernels` function, using the `registerSettlementTypeForOrcWaystation` function.

<details>
<summary>Function Signiture</summary>

```csharp
public void registerSettlementTypeForOrcWaystation(Type setType, HashSet<Type> subsettlementBlacklist)
```
</details>

A dependent mod can simply call the function, once for each settlement type.

<details>
<summary>Code Example (Dependent)</summary>

```csharp
// Inside if-statement or switch-case of "getModKernel" function for "Orcs_Plus" namespace
    Orcs_Plus.ModCore orcsPlus = kernel as Orcs_Plus.ModCore;

    orcsPlus.registerSettlementTypeForOrcWaystation(typeof(Set_ExampleRuin), new HashSet<Type> { typeof(Sub_HauntedRuin) });
    // Each settlement type must be registered separately
    orcsPlus.registerSettlementTypeForOrcWaystation(typeof(Set_ExampleWildSettlement));
```
</details>

A non-dependent mod must use reflection to dynamically aquire a reference to the function that is going to be called before it can call the function.

<details>
<summary>Code Example (Non-Dependent)</summary>

```csharp
// Inside if-statement or switch-case of "getModKernel" function for "Orcs_Plus" namespace
    // This line dynamically gets a reference to the function that you are about to call (MethodInfo), based on it's name and parameters.
    MethodInfo MI_registerSettlementTypeForOrcWaystation = kernel.GetType().GetMethod("registerSettlementTypeForOrcWaystation", new Type[] { typeof(Type), typeof(HashSet<Type>) }, false);

    // The parameters object array contains the parameters that will be passed into the function.
    object[] parameters = new object[] { typeof(Set_ExampleRuin), new HashSet<Type> { typeof(Sub_HauntedRuin) } };
    // This line calls the function by its MethodInfo, on the class instance kernel", with the parameters "parameters". 
    MI_registerSettlementTypeForOrcWaystation.Invoke(kernel, parameters);
    // Each settlement type must be registered seperately.
    parameters = new object[] { typeof(Set_ExampleWildSettlement), null };
    MI_registerSettlementTypeForOrcWaystation.Invoke(kernel, parameters);
```
</details>

The function will only fail if the Type you passed in is not a substype of `Subsettlement`.
If the settlement type has already been registered, and you pass in a blacklist, it will automatically add the new items to the existing blacklist without duplicates.

### Usage
Try not to be overzelous in utalising the subsettlement blacklist, and try to be generous in registering settlement types.

The waystations exist to prevent orcs from becoming geographically locked off as a result of minor settlements that are either un-removable, or undesireable for the player to remove. To paraphrase the game's devloper himself (BoddyTwoHands):

_"A Location is a big place. It contains a lot more than just the single settlement listed there. There is plenty of room for human villages around the Elder Tomb. The Chosen One's home location sometimes being the Elder Tomb is not a bug."_

By extension, an orc outpost, which is little more than a warehouse hidden at the Location, could easily fit in with and coexist at the same location as a Deep One Sanctum, a Dragon's Layer, a Demon Pit, a Witches Coven, or the like.