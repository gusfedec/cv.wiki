## https://app.quicktype.io/ Para transformar Json en structuras en varios lenguajes

<h1><strong>Apuntes</strong></h1>
MongoDB
https://www.mongodb.com/developer/quickstart/cheat-sheet/

Comandos básicos Git
https://gist.github.com/nicolezimerman/939e9b3dd35c615811282cd5a01c07fc

Instalar Neofetch para info en terminal

https://www.binarytides.com/linux-commands-hardware-info/

**Instalar bash-it**

https://github.com/Bash-it/bash-it

**Instalar NVM**

https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-20-04-es

**Compatibilidad con navegadores**

https://developer.microsoft.com/en-us/microsoft-edge/tools/vms/

https://caniuse.com/flexbox

https://autoprefixer.github.io/

**Libros:**
### # **https://books.goalkicker.com/**
https://github.com/EbookFoundation/free-programming-books

**Api Web**

https://swapi.dev/
Imagenes aleatorias en la nube https://picsum.photos/

## Observales
### OPERADORES DE FILTRADO

`const source$ = Rx.Observable.from([1,2,2,2,3,4,5,6,7,8]);`
`source$`
  `// distinct filtra los valores emitidos que duplicados`
 `.distinct() // 1, 2, 3, 4, 5`
  `// takeWhile filtra los elementos según un criterio, en caso de no cumplirlo emite un complete()`
  `.takeWhile(x => x < 10)`
  `// filter aplica una función de filtrado, en éste caso los valores pares`
  `.filter(x => x % 2 === 0) // 2, 4, 6, 8`
  `// toma 3 valores`
  `.take(3) // 2, 4, 6`
  `// Skip omite el primer valor emitido por el observable devuelto por anterior operador`
  `.skip(1) // 4, 6`
  `// First solo toma el primer valor.`
  `.first() // 4`
  `// Podemos filtrar a lo largo del tiempo. ThrottleTime emite el último valor después de 100 ms`
  `.throttleTime(100) // 4`
  `.subscribe(console.log); // OUTPUT >> 4`

https://pablomagaz.com/blog/como-funcionan-operadores-rxjs

https://puntotech.github.io/rxjs-docu/concepts/observer

Instalar JAVA y JAVA_HOME
https://www.digitalocean.com/community/tutorials/how-to-install-java-with-apt-on-ubuntu-20-04-es
https://www.codegrepper.com/code-examples/shell/CAPACITOR_ANDROID_STUDIO_PATH

https://techvblogs.com/blog/install-multiple-php-versions-on-ubuntu-22-04

`NOTICE: Not enabling PHP 7.1 FPM by default.`

`NOTICE: To enable PHP 7.1 FPM in Apache2 do:`

**`NOTICE: a2enmod proxy_fcgi setenvif`**

**`NOTICE: a2enconf php7.1-fpm`**


INSTALAR MYSQL 5.6
https://gist.github.com/vinodpandey/1a4b5b8228f9a000ca236820185fc3bc