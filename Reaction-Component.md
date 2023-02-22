# Overview
We are going to create a reactions component that will render the reactions block into each HTML element that have the following attribute: `data-reaction-id`. 

The component will take care of fetching all the reactions info based on the data-reaction-id, also to add remove reactions.
`data-reaction-id` must be the **unique ID** of the item that we are assigning the reactions to (post, article, review, ...)
## Implementation

### NameSpace
`buildfire.components.widget.reactions`

### Data Model
- Data will be saved in `appData`
- Reserved tag : `$$reactions`
- Model: `Reaction`

```javascript
class Reaction {
    constructor(record = {}) {
        ...
        this.itemId = record.data.itemId || undefined; // post id
        this.reactionId = record.data.reactionId|| undefined; // reaction type: "like", "love", "dislike", "celebrate" ...
        this.createdBy = record.data.createdBy || undefined; // user id
        this.isActive = record.data.isActive || undefined;
        this.lastUpdatedOn = record.data.lastUpdatedOn || undefined;
        this.lastUpdatedBy = record.data.lastUpdatedBy || undefined;
        this._buildfire: {
	   index: {
                number1: this.isActive,
		date1: this.createdOn,
		string1: this.createdBy,
			array1: [ 
				{
					string1: `itemId_${this.itemId}`,
				},
				{
					string1: `reactionId_${this.reactionId }`
				}
			]
		},
           },
       }
}
```

## Controller
### Guidlines
#### 1. Getting the reactions for a group of items
In order to limit he number of DB hits, we are going to group the fetch of the reactions info. Typical scenario will be a plugin lazy loading `N` new items, we detect the newly added items to the DOM and then hit the DB only once.

#### 2. use of Mutation Observer 
To detect new DOM Elements that have `data-reaction-id`

#### 3. Use of a Debouncer over the Mutation Observer

We will catch all the mutations that happens during a very small interval of time.
50 ms will be fair enough to collect all mutations and concatenate their `data-reaction-id` in an Array 
```javascript
// create a new MutationObserver instance
  const observer = new MutationObserver(debounce(() => {
        ...
        // check if the node has the data-reaction-id attribute
        if (node instanceof Element && node.hasAttribute("data-reaction-id")) {
          // add the value of the data-reaction-id attribute to the ids array
          newItems.push(node.getAttribute("data-reaction-id"));
        }
       ...
   }, 50)
  )
```
#### 4. Use aggregation to get the complete reactions info for the N items
```javascript
function getMultiplePostsReactions(ids) {
  buildfire.appData.aggregate({
      pipelineStages: [
        { /*stage1: filter based an array of post Ids and userId*/},
        { /*stage2: group the result post ID and reaction ID*/},
        { /*stage3: group by the post ID and constructs an array of unique reaction ID values for each post ID*/}
     ]
}
```

#### 5. Use aggregation to get the user reactions info for the N items
```javascript
function getMultiplePostsReactions(ids) {
  buildfire.appData.aggregate({
      pipelineStages: [
        { /*stage1: filter based an array of post Ids*/},
        { /*stage2: group the result post ID and reaction ID and count the number of reactions for each combination*/},
        { /*stage3: group by post ID*/}
     ]
}
```

### 6. Controller Class
`Reactions.get(arrayOfItemsIds)`

`Reactions.getUserReactions(arrayOfItemsIds)`

`Reactions.addReaction(itemId, reactionId)`

`Reactions.removeReaction(itemId, reactionId)`


## Init
![image](https://user-images.githubusercontent.com/85346951/220502842-6124f217-e0bb-495a-a1d9-84e0887bb328.png)
![image](https://user-images.githubusercontent.com/85346951/220502992-a0f120bc-29e2-4789-8a37-c700fa102455.png)

`buildfire.components.widget.reactions.init(options)`

This method takes an `options` object and init the component based on it.

`options`

- `showReactionCount`: false,
- `reactionIconLibrary`: "glyphicon",
- `reactionIcon`: "glyphicon-flash", 
- `allowRepost`: false,
- `showRepostCount`: false,
- `allowShare`: false,
- `allowComments`: false

## Append
`buildfire.components.widget.reactions.append(items)`
takes an item or array of items and render the corresponding reaction block based on each item `id`

```javascript
items = [{
	id: "Item ID"
	userReacted : false,
	reactionsCount: 0
}]
```

## Update
`buildfire.components.widget.reactions.update(item)`

update an existing reaction block (reaction count, reacted or not ..)

## Events 
`onReactionClick(event)`
`onRepostClick(event)`
`onShareClick(event)`
`onCommentClick(event)`
