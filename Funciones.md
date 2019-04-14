### void NuevoScore(string name, int score)
Permite ingresar un nuevo valor a la lista de HighScores, este debe recibir un string _name_ junto con un int _score_.

### void EliminarScoreByName(string name)
Permite eliminar un score junto a su nombre de la lista en base al string _name_ proveido. En caso de que no exista el nombre devolverá un string que lo notifique.

### void EliminarScoreByPosition(int position)
Permite eliminar un score junto a su nombre de la lista en base a al int _position_, siendo este una posición en la lista. En caso de que no exista la posición devolverá un mensaje por consola que lo notifique. 

### void GetScore(string name)
Muestra por consola el score asignado al string _name_ proveido. En caso de que no exista el nombre devolverá un mensaje por consola que lo notifique.

### int GetScoreByName(string name)
Devuelve el int _score_ asignado al string _name_ proveido. En caso de que no exista el nombre devolverá un string que lo notifique.

### int GetScoreByPosition(int position)
Devuelve el int _score_ asignado a la posicion int _position_ proveida. En caso de que no exista la posición devolverá un valor negativo.

### string GetNameByPosition(int position)
Devuelve el string _name_ asignado a la posicion int _position_ proveida. En caso de que no exista la posición devolverá un string que lo notifique.

### void GetHighScore()
Muestra por consola el nombre y score mas alto de la lista. 

### void GetTopGroup(int cant)
Muestra por consola los nombres y scores del top _cant_ de la lista. En caso de la que la _cant_ sea mayor al tamaño de la lista se mostrará la lista entera.