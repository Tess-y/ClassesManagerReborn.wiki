# Below is an auto-generated summary of the public classes and methods from the manager

# namespace `ClassesManagerReborn` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`ClassesManagerReborn::ClassCardHandler`](#classClassesManagerReborn_1_1ClassCardHandler) | A utillity class for registering classes from directly inside of unity When put on cards it lets you configure how they should be added to the registry.
`class `[`ClassesManagerReborn::ClassesRegistry`](#classClassesManagerReborn_1_1ClassesRegistry) | This is the object that used for registering cards, as well as for accessing cards that have already been registered.
`class `[`ClassesManagerReborn::ClassHandler`](#classClassesManagerReborn_1_1ClassHandler) | Implement this class to have things happen during the class regestration preiod Init is called at the start of the regestration, and PostInit is called once all Inits have finished.
`class `[`ClassesManagerReborn::ClassObject`](#classClassesManagerReborn_1_1ClassObject) | A wraper object for a class card that holds addtional data on how it interacts with the manager

## Members

#### `enum `[`CardType`](#namespaceClassesManagerReborn_1a9579daa9f5bf22be1029c40151ee7157) 

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
Entry            | The entry point of a class, normally players can only have one Entry card.
SubClass            | The entry point of a subclass, normally players can only have one SubClass card.
Branch            | Indicates a decision point on a card tree.
Gate            | Indicates a card that locks other cards behind it.
Card            | Indicates a card that is the last node in a branch.
NonClassCard            | Marks a card that should be ingnored by cards that care about classes.

A set of flags used to inform the manager about the nature of a given card.

# class `ClassesManagerReborn::ClassCardHandler` 

```
class ClassesManagerReborn::ClassCardHandler
  : public MonoBehaviour
```  

A utillity class for registering classes from directly inside of unity When put on cards it lets you configure how they should be added to the registry.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public string `[`className`](#classClassesManagerReborn_1_1ClassCardHandler_1a759ce1caef334e522a1832d0f3013c24) | The Name of the class that this card belogs to
`public `[`CardType`](#namespaceClassesManagerReborn_1a9579daa9f5bf22be1029c40151ee7157)` `[`cardType`](#classClassesManagerReborn_1_1ClassCardHandler_1a10aa312cf1af1a8e12edb90694d3cee2) | The type(s) of card that the manager should treat the card as
`public int `[`maxAllowed`](#classClassesManagerReborn_1_1ClassCardHandler_1a9027b1033e326ad403826b2293bab289) | Used to set how many of the card a player can have. 0 for infinite
`public `[`RequirementsType`](#classClassesManagerReborn_1_1ClassCardHandler_1a6726a3da11fb6a7e9fbfe4315049cf95)` `[`requirementType`](#classClassesManagerReborn_1_1ClassCardHandler_1a2f77e79b4598de7b31b82bcd596850e8) | Configures how many cards are used as a prerequisite for this card.
`public CardInfo `[`singleReq`](#classClassesManagerReborn_1_1ClassCardHandler_1abf3a241869647e6ded1f4a17eb402230) | The prerequisite card a player must have inorder to see this card
`public CardInfo[] `[`listReq`](#classClassesManagerReborn_1_1ClassCardHandler_1a24afe6fba03d75a847d87fca079a7bf3) | A list prerequisite cards a player must have all of inorder to see this card
`public CardInfo[] `[`multilistReq`](#classClassesManagerReborn_1_1ClassCardHandler_1a549a13d338d82227cdf9c5da8058a73f) | A list prerequisite cards a player must have some number of inorder to see this card"
`public int `[`multilistCount`](#classClassesManagerReborn_1_1ClassCardHandler_1a990ed0f9937873b2ad1a78c8294e28c1) | The total number of cards from the above list needed. (Dupilcates are allowed)
`public CardInfo[] `[`whiteList`](#classClassesManagerReborn_1_1ClassCardHandler_1aa1f2e3696bf13326624d11e13df70c03) | If set will make players inleigable for this card if they have any class cards Not on this list
`public CardInfo[] `[`blackList`](#classClassesManagerReborn_1_1ClassCardHandler_1a3a48dbef7ef29f868b071f04edcd103e) | If set will make players inleigable for this card if they have any class cards on this list

## Members

#### `enum `[`RequirementsType`](#classClassesManagerReborn_1_1ClassCardHandler_1a6726a3da11fb6a7e9fbfe4315049cf95) 

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
None            | Indicates no prerequisites for the card.
Single            | Indicates a single prerequisite for the card.
List            | Indicates a list of prerequisites are needed for the card.
MultiList            | Indicates some subset of a list for prerequisites are needed for the card.

enum indicating which requirement schema to use

# class `ClassesManagerReborn::ClassesRegistry` 

This is the object that used for registering cards, as well as for accessing cards that have already been registered.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline `[`ClassObject`](#classClassesManagerReborn_1_1ClassObject)` `[`Register`](#classClassesManagerReborn_1_1ClassesRegistry_1ad16131ba6d517329eec0749cfb6d4556)`(CardInfo card,`[`CardType`](#namespaceClassesManagerReborn_1a9579daa9f5bf22be1029c40151ee7157)` type,int CardLimit)` | Registers a card with the manager.
`public inline `[`ClassObject`](#classClassesManagerReborn_1_1ClassObject)` `[`Register`](#classClassesManagerReborn_1_1ClassesRegistry_1a8f35aee2ccdd1cd4c93b52150129b208)`(CardInfo card,`[`CardType`](#namespaceClassesManagerReborn_1a9579daa9f5bf22be1029c40151ee7157)` type,CardInfo RequiredClass,int CardLimit)` | Registers a card with the manager.
`public inline `[`ClassObject`](#classClassesManagerReborn_1_1ClassObject)` `[`Register`](#classClassesManagerReborn_1_1ClassesRegistry_1a3cd50d7fb08c141e656b003db2471ea4)`(CardInfo card,`[`CardType`](#namespaceClassesManagerReborn_1a9579daa9f5bf22be1029c40151ee7157)` type,CardInfo[] RequiredClassTree,int CardLimit)` | Registers a card with the manager.
`public inline `[`ClassObject`](#classClassesManagerReborn_1_1ClassObject)` `[`Register`](#classClassesManagerReborn_1_1ClassesRegistry_1a314f2125a91e9aec0cd157cc22bcf3ab)`(CardInfo card,`[`CardType`](#namespaceClassesManagerReborn_1a9579daa9f5bf22be1029c40151ee7157)` type,CardInfo RequiredClassesTree,int CardLimit)` | Registers a card with the manager.
`public inline `[`ClassObject`](#classClassesManagerReborn_1_1ClassObject)` `[`Get`](#classClassesManagerReborn_1_1ClassesRegistry_1abf73c57110525f183e9f3844e3879e62)`(CardInfo card)` | Retrieves the class object for a card that has been registered with the classes registry.
`public inline List< `[`ClassObject`](#classClassesManagerReborn_1_1ClassObject)` > `[`GetClassObjects`](#classClassesManagerReborn_1_1ClassesRegistry_1af5b1fdd72021fd76da4edd4bf6ccd9ab)`(`[`CardType`](#namespaceClassesManagerReborn_1a9579daa9f5bf22be1029c40151ee7157)` type,bool includeNonClass)` | Gets all class cards of a specific type.
`public inline List< `[`ClassObject`](#classClassesManagerReborn_1_1ClassObject)` > `[`GetClassObjects`](#classClassesManagerReborn_1_1ClassesRegistry_1af954c024b3148d6ca47b8243766a685e)`(`[`CardType`](#namespaceClassesManagerReborn_1a9579daa9f5bf22be1029c40151ee7157)` type,`[`CardType`](#namespaceClassesManagerReborn_1a9579daa9f5bf22be1029c40151ee7157)` excluded,bool includeNonClass)` | Gets all class cards of a specific type and not of another type.
`public inline List< CardInfo > `[`GetClassInfos`](#classClassesManagerReborn_1_1ClassesRegistry_1a0f241be80949f991be580e3b8e8e6476)`(`[`CardType`](#namespaceClassesManagerReborn_1a9579daa9f5bf22be1029c40151ee7157)` type,bool includeNonClass)` | Gets all card infos for class cards of a specific type.
`public inline List< CardInfo > `[`GetClassInfos`](#classClassesManagerReborn_1_1ClassesRegistry_1aa0e19a7892e05b509e63e5b3617c607d)`(`[`CardType`](#namespaceClassesManagerReborn_1a9579daa9f5bf22be1029c40151ee7157)` type,`[`CardType`](#namespaceClassesManagerReborn_1a9579daa9f5bf22be1029c40151ee7157)` excluded,bool includeNonClass)` | Gets all card infos for class cards of a specific type and not of another type.

# class `ClassesManagerReborn::ClassHandler` 

Implement this class to have things happen during the class regestration preiod Init is called at the start of the regestration, and PostInit is called once all Inits have finished.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public IEnumerator `[`Init`](#classClassesManagerReborn_1_1ClassHandler_1aeea25d610a1d1141b3af46c8f76c8fea)`()` | This is where the logic for regestering your class cards with the manager should go. It is best practise to yeil until you are sure all of your cardInfos actually exist.
`public inline virtual IEnumerator `[`PostInit`](#classClassesManagerReborn_1_1ClassHandler_1a4b7260f5d83b6f3ed289b890c18e5d08)`()` | If you need any logic to run after All classes have been set up, It should be put here. In most cases this is unneeded.


# class `ClassesManagerReborn::ClassObject` 
A wraper object for a class card that holds addtional data on how it interacts with the manager

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} `[`CardType`](#namespaceClassesManagerReborn_1a9579daa9f5bf22be1029c40151ee7157)` `[`type`](#classClassesManagerReborn_1_1ClassObject_1a2fdc0d797a2aaca8f1f56d9e58fe5af9) | The 
`{property} List< CardInfo > `[`WhiteList`](#classClassesManagerReborn_1_1ClassObject_1a9a56100a15fabe2ed887e39389659ee3) | The list of Class or Subclass cards a player can have while still bein eligable for this Class/Subclass.
`{property} List< CardInfo > `[`BlackList`](#classClassesManagerReborn_1_1ClassObject_1aa9f45780c205ff0c9cf88d659ad6f655) | The list of extra cards that make a player unable to get this card.
`public CardInfo `[`card`](#classClassesManagerReborn_1_1ClassObject_1a2100f07230e405469cca0c0e46689254) | The CardInfo of the associated card
`public CardInfo[][] `[`RequiredClassesTree`](#classClassesManagerReborn_1_1ClassObject_1aab89c4a1bc20595131fa92dec3c79d89) | A nested list detaling all posible combinations of prerequistes for the card
`public int `[`cap`](#classClassesManagerReborn_1_1ClassObject_1a2a484d4daab4e3af8588df51769440a2) | The totall number of copies a player can have. (0 for infinite)
`public inline `[`ClassObject`](#classClassesManagerReborn_1_1ClassObject)` `[`WhitelistAll`](#classClassesManagerReborn_1_1ClassObject_1a3a38049c6b0b9aefdb0c92b3df0cba67)`(bool value)` | Sets wether to act as if all cards are on the whitelist.
`public inline `[`ClassObject`](#classClassesManagerReborn_1_1ClassObject)` `[`Whitelist`](#classClassesManagerReborn_1_1ClassObject_1a9e08ae42559f3ccd77efe70bbdb3acc6)`(CardInfo card)` | Adds a card to the whitelist.
`public inline `[`ClassObject`](#classClassesManagerReborn_1_1ClassObject)` `[`DeWhitelist`](#classClassesManagerReborn_1_1ClassObject_1a50494de7c40db10043eeb96b719f6bef)`(CardInfo card)` | removes a card from the whitelist
`public inline `[`ClassObject`](#classClassesManagerReborn_1_1ClassObject)` `[`Blacklist`](#classClassesManagerReborn_1_1ClassObject_1a7ad505775c73a2510b1e3f8dee33b99d)`(CardInfo card)` | Adds a card to the blacklist.
`public inline `[`ClassObject`](#classClassesManagerReborn_1_1ClassObject)` `[`DeBhitelist`](#classClassesManagerReborn_1_1ClassObject_1af4a95cdfa365f0f68ca91fd2b6003398)`(CardInfo card)` | removes a card from the blacklist
`public inline bool `[`PlayerIsAllowedCard`](#classClassesManagerReborn_1_1ClassObject_1af6f0990f385900dba9981daab36c45ef)`(Player player)` | Checks if the given player is allowed to have the class card under the classes system.
`public inline bool `[`SimulatedPlayerIsAllowedCard`](#classClassesManagerReborn_1_1ClassObject_1ac9aa2ef999c425cb34c044c79f7fdf65)`(int playerID,List< CardInfo > currentCards)` | Checks if the given player is allowed to have the class card under the classes system, While pretending that they have exactly the cards provided.



# namespace `ClassesManagerReborn::Util` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`ClassesManagerReborn::Util::ClassNameMono`](#classClassesManagerReborn_1_1Util_1_1ClassNameMono) | Can be added to cards to add text to the lower right hand cornner.
`class `[`ClassesManagerReborn::Util::Task`](#classClassesManagerReborn_1_1Util_1_1Task) | TaskManager.cs

# class `ClassesManagerReborn::Util::ClassNameMono` 

```
class ClassesManagerReborn::Util::ClassNameMono
  : public MonoBehaviour
```  

Can be added to cards to add text to the lower right hand cornner.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public string `[`className`](#classClassesManagerReborn_1_1Util_1_1ClassNameMono_1aafe0571dc987b3bbdb4c6527c08fa722) | The text that will appear in the lower right hand corner of the card.
`public Color `[`ClassDefult`](#classClassesManagerReborn_1_1Util_1_1ClassNameMono_1a65285c58f122f620263bca3e8b1dcd9e) | The color the top 2 corners of Class cards will be (Black to disable)
`public Color `[`SubClassDefult`](#classClassesManagerReborn_1_1Util_1_1ClassNameMono_1ab836a0e33e19ba69f15a51b82e4bffbc) | The color the top 2 corners of SubClass cards will be (Black to disable)
`public Color `[`color1`](#classClassesManagerReborn_1_1Util_1_1ClassNameMono_1a1546da20e596796a97c307856d6b3660) | The color the top 2 corners of the card will be (Black for defualt)
`public Color `[`color2`](#classClassesManagerReborn_1_1Util_1_1ClassNameMono_1a71d5e8e31bbc87f7ba2294a43df035f0) | The color the Botton 2 corners of the card will be (Black for defualt)
---

File generated by [Moxygen](https://sourcey.com/moxygen)