# Overview
We are going to create a reactions component that will render the reactions block into each HTML element.

The component will take care of fetching all the reactions info, also to add remove reactions.
We are going to cover widget side only in this scope, however possible integration to the CP may be available in the next sprint.

## Implementation

### NameSpace
`buildfire.components.reactions`

### Data Model ReactionsSummary
- Data will be saved in `appData`
- Reserved tag : `$$reactionsSummary`
- Model: `ReactionsSummary`

```javascript
class ReactionsSummary {
 id,
 itemId,
 reactions : [{type, count, lastReactionBy}] // for now, lastReactionBy should be set when calling increment() only. when calling decrement() we should set it to null.
 _buildfire.index: {
	string1: itemId,
	array1 : [{string1: type}] // type = like, heart, ...
  }
}
```
### DataAccess ReactionsSummaries

```javascript
class ReactionsSummaries {
         get([itemIds]){

        },

         // reactionType: like, heart, ...
	increment({reactionSummaryId, reactionType}){
		filter: {
			id: reactionSummaryId,
			"reactions.type": reactionType
		},
		$inc : {"reactions.count" : 1} ...
            }
	}


	decrement({reactionSummaryId, reactionType}){
		filter: {
			id: reactionSummaryId,
			"reactions.type": reactionType
		},
		$inc : {"reactions.count" : -1} ...	
	}

}

```
### Data Model Reaction
- Data will be saved in `appData`
- Reserved tag : `$$reactions`
- Model: `Reaction`

```javascript
Class Reaction {
 id,
 itemId,
 userId,
 reactions : [{type}] // object (type)
 _buildfire.index: {
	string1: itemId+"-"+userId,
	array1 : [{string1: itemId+"-"+type}]
 }
}
```


### DataAccess Reactions
```javascript
class Reactions {
  add(reaction){
   ... 
   // add analytics (reaction title)
  }
  remove(reactionId){}
  get({itemId, reactionType, pageIndex, pageSize}){} // fetch who reacted for specific item
  getByUserId(userId, [itemIds]) // array of item ids
}
```
### ReactionsTypes
```javascript
class ReactionsTypes{
  get types(){
    return [{type: "like, title: "like", color:"#FF0000", url:"thumbs_up"},...]
  }
}
```


## UI Init

```javascript
let postReactions = new buildfire.components.reactions({
 itemId, 
 selector, // make sure that selector is valid
 types:[{type:"like", title: "Like", color: "#000000"}], // type should be incase sensitive, always convert the provided type to lowercase
 showCount: false, // default false
 showUsersReactions: false, // show who reacted for each reaction
 onReaction :  (event) => {
  event.reactionType, ...
 }
}
```

```javascript
<div bf-reactions="{itemId,types, showCount, showUsersReactions}"></div>

or

<div bf-reactions-itemid="item-id" bf-reactions-types="[{type:"like", title: "Like", color: "#000000"}]" bf-reactions-on-reaction=""></div>

buildfire.components.reactions.build(selector)

```


### Guidlines

#### 1. Use of a Debouncer
- Debounce the call of `new buildfire.components.reactions(options)` for (50ms) and concat the itemIds into an array that feed  `ReactionsSummaries.get()` and `Reactions.getByUserId()`
- Make sure to automatically apply the user events (react or  cancel reaction) without waiting for the DB callback. Once the callback is ready we can rollback the reaction state if there is any error.

## Events 
`onReaction(event)`

## Analytics
We will track each reaction click action
