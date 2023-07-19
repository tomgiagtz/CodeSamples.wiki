# Gameplay Programming Samples

Designing and implementing gameplay features is incredibly rewarding. Here is a collection of abilities, AI, state machines, and other gameplay elements I built.

***

## Bean Bandits | Player Generated Boardgame
![](https://github.com/tomgiagtz/CodeSamples/blob/main/Media/BeanBandits/camchanges.gif)
The idea from this was _loaned_ from [Betrayal at the House on the Hill](https://boardgamegeek.com/boardgame/10547/betrayal-house-hill).
There is a deck of cards that represents passages through a temple. As players explore, they "pick" a card and place it to continue exploring. At the end of the round, they all play a minigame, a la Mario Party.

Each passage is represented as a Tile implemented using a state machine:
```c#
public void OnPlayerEnterTile(PawnPlayerController _player) {
        
        switch (tileType) {
            case TileType.Start:
                if (debug.showDebug && debug.logState) Debug.Log("Player entered start tile");
                Vector2Int playerHomePos = BoardManager.Instance.GetStartPosition((int) _player.playerIndex);

                if (playerHomePos == position) {
                   _player.StashRelics();
                }
            break;
            case TileType.Trap:
                if (debug.showDebug && debug.logState) Debug.Log("Player entered trap tile");
                _player.numMovesSinceSpecialTile = 0;
                animator.HandleTrapTile(_player, () => _player.HandleTrap());
                break;
            case TileType.Treasure:
                if (debug.showDebug && debug.logState) Debug.Log("Player entered treasure tile");
                if (!animator.hasGem) return;
                if (_player.AddRelic()) {
                    animator.MoveGemToPlayer(_player);
                } else {
                    if (debug.showDebug && debug.logState) Debug.Log("Player has no room for relic");
                    animator.MoveGemToPlayer(_player, canPlayerHold: false);
                }
                _player.numMovesSinceSpecialTile = 0;
                // animator.SetState(TileState.Error);
                break;
            default:
                _player.numMovesSinceSpecialTile++;
                break;
        }
```

Tiles are **not** MonoBehaviors, they act as a Model in the MVC design pattern. A ScriptableObject defines each type of tile, and holds a reference to a set of Prefabs, which are selected at random when a tile is chosen:
```c#




