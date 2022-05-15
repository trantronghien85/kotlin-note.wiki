## Toán tử một ngôi
## Toán tử 2 ngôi
![](https://github.com/trantronghien85/kotlin-note/blob/main/operator_fun.png)

## Infix notation(trung tố)
ex thường thấy:    `val map: MutableMap<String, String> = mutableMapOf("key" to "value")`

example với infix: 
```
class Fly(var currentPlace: String) {
 infix fun flyTo(nextPlace: String) {
     println("The plane fly from $currentPlace to $nextPlace")
 }
}
val plane1 = Fly("Japan")
plane1 flyTo "Japan" //print: The plane fly from Ha Noi to Japan
plane1.flyTo("Japan") //print: The plane fly from Ha Noi to Japan
```
