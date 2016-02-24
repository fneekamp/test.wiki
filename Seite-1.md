Test
```javascript
var ctx = document.getElementById("c").getContext("2d"),

line = g2(); // Linien-Objekt
circle = g2(); // Kreis-Objekt
g = g2({cartesian: true}) // Basis-Element
		.grid() // Erstellt ein Gitter
		.use(line, {x:100,y:200}) // Nutzt Linien-Objekt und verschiebt dieses um 100 px nach oben und 200 px nach rechts
		.use(circle, {x:100,y:100}); // Nutzt Kreis-Objekt und verschiebt dieses um 100 px nach oben und nach rechts

line
.style({lw:5,ls:"#27ae60"}) // Linien-Style
.p().m(0,0).l(150,20).l(300,0).stroke(); // Polygonzug

circle
.style({lw:5,ls:"#d35400",fs:"#e67e22"}) // Kreis-Style
.cir(20,0,20)    // cir(x,y,r)
.cir(280,0,20); // cir(x,y,r)

g.exe(ctx); // Zeichnet die Grafik
```