# Overview
We are going to create a reactions component that will render the reactions block into each HTML element.

The component will take care of fetching all the reactions info, also to add remove reactions.
## Implementation

### NameSpace
`buildfire.components.widget.reactions`

### Data Model ReactionsSummary
- Data will be saved in `publicData` or `appData`
- Reserved tag : `$$reactionsSummary`
- Model: `ReactionsSummary`

```javascript
class ReactionsSummary {
 id,
 itemId,
 reactions : [{key,count}]
 _buildfire.index: {
	string1: itemId,
	array1 : [{string1: key}] // key = like, heart, ...
  }
}
```
### DataAccess ReactionsSummaries

```javascript
class ReactionsSummaries {
         get([itemIds]){

        },

         // reactionKey: like, heart, ...
	incrementCount({reactionSummaryId, reactionKey}){
		filter: {
			id: reactionSummaryId,
			"reactions.key": reactionKey
		},
		$inc : {"reactions.count" : 1} ...
            }
	}


	decrementCount({reactionSummaryId, reactionKey}){
		filter: {
			id: reactionSummaryId,
			"reactions.key": reactionKey
		},
		$inc : {"reactions.count" : -1} ...	
	}

}

```
### Data Model Reaction
- Data will be saved in `publicData` or `appData`
- Reserved tag : `$$reactions`
- Model: `Reaction`

```javascript
Class Reaction {
 id,
 itemId,
 userId,
 reactions : [{key}] // object (key)
 _buildfire.index: {
	string1: itemId+"-"+userId,
	array1 : [{string1: itemId+"-"+key}]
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
  get({itemId, reactionKey, pageIndex, pageSize}){} // fetch who reacted for specific item
  getByUserId(userId, [itemIds]) // array of item ids
}
```
### ReactionsKeys
```javascript
class ReactionsKeys{
  get Keys(){
    return [{key: "like, color:"#FF0000", url:"thumbs_up"},...]
  }
}
```


## UI Init

```javascript
let postReactions = new buildfire.components.widget.reactions({
 itemId, 
 selector, // make sure that selector is valid
 reactions = [{key:"like", title: "Like", color: "#000000"}],
 showCount: false, // default false
 showUsersReactions: false, // show who reacted for each reaction
 onReaction = (event) => {
  event.reactionKey, ...
 }
}
```

### Guidlines

#### 1. Use of a Debouncer
- debounce the call of `new buildfire.components.widget.reactions(options)` for (50ms) and concat the itemIds into an array that feed  `ReactionsSummaries.get()` and `Reactions.getByUserId()`

## Events 
`onReaction(event)`

## Analytics
We will track each reaction click action
