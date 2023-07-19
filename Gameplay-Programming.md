# Gameplay Programming Samples

Designing and implementing gameplay features is incredibly rewarding. Here is a collection of abilities, AI, state machines, and other gameplay elements I built.

Use the wiki navigation to the right to browse samples.

***

## Bean Bandits | Player Generated Boardgame
![](https://github.com/tomgiagtz/CodeSamples/blob/main/Media/BeanBandits/camchanges.gif)
The idea from this was _loaned_ from [Betrayal at the House on the Hill](https://boardgamegeek.com/boardgame/10547/betrayal-house-hill).
There is a deck of cards that represents passages through a temple. As players explore, they "pick" a card and place it to continue exploring. At the end of the round, they all play a minigame, a la Mario Party.


### Tiles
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
[CreateAssetMenu(fileName = "Tile", menuName = "Board Game Objects/Tile", order = 1)]
public class TileData : ScriptableObject {

    public TileType tileType;
    public Mesh mesh;

    public GameObject[] prefabs;
    
    public bool endsTurnOnReveal;
    public bool hasGem = false;


    [Tooltip("[North, East, South, West]")]
    public bool[] connections = new bool[] {true, true, true, true};


    public int GetNumConnections() {
        int res = 0;
        for (int i = 0; i < connections.Length; i++) {
            if (connections[i]) {
                res++;
            }
        }
        return res;
    }

    public GameObject GetPrefab() {
        if (prefabs != null && prefabs.Length > 0) {
            return prefabs[Random.Range(0, prefabs.Length)];
        }
        return null;
    }
}




public enum TileType {
        Corner,
        Cross,
        Tcross,
        Hall,
        Start,
        Treasure,
        Trap,
        Hidden
}
```

Finally, the TileAnimator class is a MonoBehavior and acts as a View class from MVC. Given a tile, it represents the visuals of a tile, and instances and animates the prefab. All animations are done using a [Tweening library from Surge](https://surge.pixelplacement.com/tween.html)
```c#
// create visuals from tile data
public void SetType(TileData tileData) {
        data = tileData;
        hasGem = data.hasGem;
        Mesh newMesh = Instantiate(data.mesh);
        meshFilter.sharedMesh = newMesh;
        if (data.tileType == TileType.Hidden && state != TileState.Highlighted) {
            HideMesh();
        }
        
        if (data.GetPrefab() != null && decoPrefab == null) {
            decoPrefab = Instantiate(data.GetPrefab(), transform);
        }   
}

// animate rotation of tile
 public void SetRotation(Direction dir, bool animate = true) {
        rotation = dir;
        
        if (animate) {
            Tween.Rotation(transform, Tile.DirectionToEulerAngles(dir), 0.5f, 0, Tween.EaseInOut);
        } else {
            transform.rotation = Quaternion.Euler(Tile.DirectionToEulerAngles(dir));
        }
} 
```





