# lab7-1.2.3.4
<!DOCTYPE html>
<html>
<head>
    <title>Javaaaaa</title>
</head>
<body>

   /*Tapşırıq 1*/

    <h2>Yazılan mətni göstər</h2>

    <input type="text" id="yazi" placeholder="Bura nəsə yaz">
    <button onclick="metngoster()">Göstər</button>

    <p id="cavab"></p>

    <hr>


    /*Tapşırıq 2 */

    <h2>Sadə kalkulyator</h2>

    <input type="number" id="a" placeholder="Birinci ədəd">
    <input type="number" id="b" placeholder="İkinci ədəd">

    <button onclick="topla()">+</button>
    <button onclick="cix()">-</button>

    <p id="c"></p>

    <hr>


    /*Tapşırıq 3 */

    <h2>Sayğac</h2>

    <h1 id="say">0</h1>

    <button onclick="artir()">Artır</button>
    <button onclick="azalt()">Azalt</button>

    <hr>


    /*Tapşırıq 4*/

    <h2>Faktorial Hesablama</h2>

    <input type="number" id="eded">

    <button onclick="hesabla()">
        Hesabla
    </button>

    <p id="netice"></p>


    <script>

        // Tapşırıq 1

        function metngoster() {

            let daxilEdilenMetn = document.getElementById("yazi").value;

            document.getElementById("cavab").innerText = daxilEdilenMetn;
        }



        // Tapşırıq 2

        function toplama() {

            let a = Number(document.getElementById("a").value);

            let b = Number(document.getElementById("b").value);

            document.getElementById("c").innerText =
                "Nəticə: " + (a + b);
        }


        function cixma() {

            let a = Number(document.getElementById("a").value);

            let b = Number(document.getElementById("b").value);

            document.getElementById("neticə").innerText =
                "Nəticə: " + (a - b);
        }



        // Tapşırıq 3

        let saygac = 0;

        function artir() {

            saygac++;

            document.getElementById("say").innerText = saygac;
        }


        function azalt() {

            saygac--;

            document.getElementById("say").innerText = saygac;
        }



        // Tapşırıq 4

        function hesabla() {

            let eded =
                Number(document.getElementById("eded").value);

            let faktorial = 1;

            for(let i = 1; i <= eded; i++) {

                faktorial = faktorial * i;
            }

            console.log(faktorial);
        }

    </script>

</body>
</html>
