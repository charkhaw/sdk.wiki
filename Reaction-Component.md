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
        this.lastUpdatedOn = record.data.lastUpdatedOn || undefined;
        this.lastUpdatedBy = record.data.lastUpdatedBy || undefined;
        this._buildfire: {
	   index: {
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
