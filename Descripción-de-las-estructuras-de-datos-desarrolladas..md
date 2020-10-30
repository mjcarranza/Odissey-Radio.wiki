## Lista Simplemente Enlazada
Esta estructura se aprende inicialmente en el curso anterior, se compone de otra sub estructura que denotamos como `Node`, la cual se utiliza como recipiente para dos valores: un valor `data` que es lo que almacena este "Nodo", y un puntero `*nextPtr` que almacena una _referencia en memoria_ a otro nodo. Para efectos de esta estructura, su uso en el proyecto y el lenguaje C++, todas estas referencias se manejan con _pointers_ o punteros.


La lista entonces se resume en un conjunto de estos `Node`, como se ha visto en otras implementaciones. Para efectos de este proyecto, decidimos implementarla como un _Generic_, o sea que la lista es un _template_ que se puede usar para almacenar un tipo de dato arbitrario que se decide al momento que la lista se instancia, se puede ver en el código con el siguiente fragmento.

```cpp
template<typename T>
class MyLinkedList{
private:
    int len{};
    Node<T> * head;
    Node<T> * tail;
public:
    MyLinkedList();
    ~MyLinkedList();
    void add(T data);
    T get(int index);
    Node<T> * getHead();
    Node<T> * getTail();
    int getLen();
};
```


Respecto con el uso dado a esta estructura en el proyecto, se usó en las pruebas iniciales para manejar archivos CSV y cargar parte de su contenido a memoria.