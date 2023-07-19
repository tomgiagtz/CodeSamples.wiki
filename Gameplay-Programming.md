# Gameplay Programming Samples

Designing and implementing gameplay features is incredibly rewarding. Here is a collection of abilities, AI, state machines, and other gameplay elements I built.

***

## Bean Bandits | Player Generated Boardgame
![](https://github.com/tomgiagtz/CodeSamples/blob/main/Media/BeanBandits/camchanges.gif)
The idea from this was _loaned_ from [Betrayal at the House on the Hill](https://boardgamegeek.com/boardgame/10547/betrayal-house-hill).
There is a deck of cards that represents passages through a temple. As players explore, they "pick" a card and place it to continue exploring. At the end of the round, they all play a minigame, a la Mario Party.

Each passage is represented as a Tile implemented using a state machine:
```c#
public void SetState(TileState _state) {
        state = _state;
        
        switch (state) {
            case TileState.Hidden:
                OnHidden();
                break;
            case TileState.Revealing:
                OnRevealing();
                break;
            case TileState.Revealed:
                OnRevealed();
                break;
            case TileState.Highlighted:
                OnHighlighted();
                break;
            case TileState.Rotating:
                OnRotating();
                break;
            case TileState.Placing:
                OnPlacing();
                break;
            case TileState.Error:
                OnError();
                break;
            default:
                break;
        }
    }
```




