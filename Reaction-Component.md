We are going to create a reaction component that will render the reaction block into each HTML element that have the following attribute: `data-reaction-id`

## Init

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
