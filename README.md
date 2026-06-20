# redemi
JavaScript Arrays & Mechanisms Lecture Note


Мундариҷа (Table of Contents)
Структураи маълумот чист?

Массив (Array) дар JavaScript

Тағир додани элементҳо ва Индексҳо

Методҳои Массив (Array Methods)

Деструктуризатсия (Destructuring Assignment)

Оператори Spread (Паҳнкунанда)

Параметрҳои Rest (Ҷамъкунанда)

1. Струкруктураи маълумот чист?
Структураи маълумот (Data Structure) — ин усули ташкил ва нигоҳдории маълумот дар хотираи компютер мебошад, ки барои дастрасӣ ва коркарди самаранок хизмат мекунад. Он муайян мекунад, ки маълумот чӣ тавр ҷойгир ва идора карда мешавад.

Намудҳои асосии сохторҳо:
Arrays (Массивҳо): Рӯйхати оддии элементҳо.

Trees (Дарахтҳо): Сохтори иерархиявӣ.

Stack (Стек): Сохтори "Аввал даромад, охир баромад" (LIFO).

2. Массив (Array) дар JavaScript
Массив ин объекти махсус аст, ки метавонад дар як тағирёбанда якчанд қиматро (дилхоҳ намуди маълумотро) нигоҳ дорад. Дар JavaScript элементҳои массив дар индексҳои рақамӣ нигоҳ дошта мешаванд.

Хусусиятҳои массив:
Метавонад намудҳои гуногуни маълумотро нигоҳ дорад (String, Number, Boolean, null).

Индексатсия ҳамеша аз 0 оғоз меёбад.

Мисоли код:
JavaScript
// Сохтани массив бо истифода аз Array Literal
let arr = [1, 2, "Three", true, null];

// Дастрасӣ ба элементҳо аз рӯи индекс
console.log(arr[0]); // 1
console.log(arr[2]); // "Three"
3. Тағир додани элементҳо ва Индексҳо
Шумо метавонед элементҳои массивро тавассути дастрасӣ ба индекси онҳо тағир диҳед ё элементи нав илова кунед.

Хусусият:
Агар шумо элементро ба индекси хеле дур илова кунед, индексҳои байнӣ undefined мешаванд.

Мисоли код:
JavaScript
let practiceArr = [1, 2, 3];

// 1. Илова кардани элемент ба индекси нав
practiceArr[3] = 5; 
console.log(practiceArr); // Натиҷа: [1, 2, 3, 5]

// 2. Тағир додани элементи мавҷуда
practiceArr[1] = true;
console.log(practiceArr); // Натиҷа: [1, true, 3, 5]
4. Методҳои Массив (Array Methods)
Методҳо ба 3 гурӯҳи асосӣ ҷудо мешаванд:

А) Методҳое, ки массиви аслиро тағир медиҳанд (Mutate parent)
push() — Илова ба охир

pop() — Нест кардан аз охир

unshift() — Илова ба аввал

shift() — Нест кардан аз аввал

splice(start, deleteCount, item1...) — Илова ё нест кардан аз дилхоҳ ҷой

JavaScript
let list = ["Apple", "Banana"];

list.push("Orange");       // ["Apple", "Banana", "Orange"]
list.pop();                // ["Apple", "Banana"]
list.unshift("Mango");     // ["Mango", "Apple", "Banana"]
list.shift();              // ["Apple", "Banana"]
list.splice(1, 1, "Kiwi"); // ["Apple", "Kiwi"] (Banana нест шуд)
Б) Методҳое, ки массиви навро бармегардонанд (Return new parent)
concat() — Пайваст кардани массивҳо

slice(start, end) — Бурида гирифтани қисми массив

join(separator) — Табдил додан ба матн бо нишона

toReversed() — Чаппа кардани массив бе тағири асли волидайн

JavaScript
let num1 = [1, 2];
let num2 = [3, 4];

let combined = num1.concat(num2); // [1, 2, 3, 4]
let sliced = combined.slice(1, 3); // [2, 3]
let joined = combined.join("-");   // "1-2-3-4"
let reversed = combined.toReversed(); // [4, 3, 2, 1]
В) Методҳое, ки танҳо қиматро бармегардонанд (Return new value)
includes(element) — Санҷиши мавҷудият (true/false)

indexOf(element) — Ёфтани индекси элемент (агар набошад -1)

JavaScript
let tech = ["JS", "HTML", "CSS"];

console.log(tech.includes("JS"));   // true
console.log(tech.indexOf("HTML"));  // 1
console.log(tech.indexOf("Python")); // -1
5. Деструктуризатсия (Destructuring Assignment)
Ин синтаксиси махсусест, ки имкон медиҳад элементҳоро аз массив ё объектҳо "кушоед" ва мустақиман ба тағирёбандаҳои алоҳида гузоред.

Хусусият:
Кодро кӯтоҳ ва хонданиашро осон мекунад.

Мисоли код:
JavaScript
let rgb = [255, 120, 0];

// Деструктуризатсияи массив
let [red, green, blue] = rgb;

console.log(red);   // 255
console.log(green); // 120
console.log(blue);  // 0
6. Оператори Spread (Паҳнкунанда)
Синтаксиси ... (Spread) барои нусхабардорӣ ё паҳн кардани элементҳои массив ба даруни массиви нав ё функсия хизмат мекунад.

Хусусият:
Барои сохтани "Shallow copy" (нусхаи сатҳӣ)-и массив истифода мешавад, то массиви аслӣ бетағйир монад.

Мисоли код:
JavaScript
let original = [1, 2, 3];
// Нусхабардорӣ бо Spread
let copy = [...original];

copy.push(4);
console.log(original); // [1, 2, 3] — аслиаш тағир наёфт
console.log(copy);     // [1, 2, 3, 4]
7. Параметрҳои Rest (Ҷамъкунанда)
Синтаксиси ... (Rest) ба функсия имкон медиҳад, ки шумораи номаҳдуди аргументҳоро ҳамчун як массив қабул кунад. Он одатан дар охири аргументҳо меояд.

Хусусият:
Ҳамаи аргументҳои боқимондаи ба функсия омадаро дар як массив ҷамъ мекунад.

Мисоли код:
JavaScript
function myFunction(first, second, ...manyMoreArgs) {
    console.log("Аввал:", first);
    console.log("Дуюм:", second);
    console.log("Боқимондаҳо:", manyMoreArgs);
}

myFunction("one", "two", "three", "four", "five");
// Натиҷа:
// Аввал: "one"
// Дуюм: "two"
// Боқимондаҳо: ["three", "four", "five"]