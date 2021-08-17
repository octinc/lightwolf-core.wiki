Lightwolf-core exports a game class.

You can use the following code to create a lightwolf-core class:

```js
var lwcore = require("lightwolf-core");
var Game = lwcore(config);
```

There is the `config` you should transfer: 

1. ```js
   config.people: Number
   ```

    `config.people` is the number of people in game.

2. ```js
   config.identity: Array
   ```

    `confid.identity` is the array of identity.

    The elements in this array should be a object, contains two elements `type` and `num`, the type of this identity and the number of people.

3. ```js
   config.passIdentity: Function (Game, id, identity)
   ```

    `config.passIdenty` is a function to pass identity message to player.

    `Game` is the main object.

    `id` is the id of player ( in the range of [0, config.people) ).

    `identity` is the identity of the player.

4. ```js
   config.act: Function (Game, id, identity): Object
   ```

    `config.act` is a function to get player's action.

    The arguments is the same as `config.passIdentity`.

    You should return a `Object` which means the player's action.

The final object is: 

```js
config = {
    people: Number,
    identity: Array,
    passIdentity: Function (Game, id, identity),
    act: await Function (Game, id, identity): Object,
    
};
```