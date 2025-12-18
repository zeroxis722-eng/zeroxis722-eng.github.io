<!DOCTYPE html>
<html>

<!--C'est les headers ça ne s'affiche pas sur la page-->

<head>
    <style>
        body {
            background-color: rgb(235, 235, 235);
        }

        h1 {
            color: #2a9d8f;
        }

        h2 {
            color: #00437a;
        }

        li {
            color: #264653;
        }

        p {
            font-size: 16px;
            color: #264653;
        }
    </style>
</head>

<!--Le titre de la page-->

<body>
    <div>
        <section>
            <h1>Bonjour !</h1>
            <p>Voila une page test codée par Paolo et un peu chat GPT je dois l'avouer.</p>
        </section>
    </div>

<!--liste de choses a tester sur cette page-->

    <div>
        <h2>Donc voila une liste des choses a tester sur cette page</h2>
        <ol>
            <li>je dois essayer de mettre des photos et pourquoi pas avec un lien dessus</li>
            <li>faut que je teste la balise < a > en mettans des liens et la balise < span > pour styliser mon texte</li>
            <li>faire un petit paragraphe en complement</li>
            <li>et puis bah pour l'instant j'ai pas d'idée mais je modifirais ça plus tard</li>
            <li>faut que je crée un formulaire ça peut être interessant</li>
        </ol>
    </div>

<!--section avec image et lien-->

    <div>
        <section>


            <article>
                <div style="text-align: center;">
                    <h2>Voila une image avec un lien dessus par exemple</h2>
                    <a href="https://coddy.tech/journeys/html/fundamentals" target="_blank"><img src="https://imgs.search.brave.com/BWFy0xAm0LUE20h-0NlUjsoeVIpc1G-GToq1KznUWFk/rs:fit:860:0:0:0/g:ce/aHR0cHM6Ly9jZG4t/aWNvbnMtcG5nLmZs/YXRpY29uLmNvbS8x/MjgvOTE5LzkxOTgy/Ny5wbmc" alt="C'est une photo lien vers mon parcours coddy"></a>
                </div>
            </article>

            <article>
                <p>et donc voici une <i>image</i> qui mene a <span style="font-weight:bold; color:green">mon compte coddy</span> mais bien sur il y a que moi qui puisse se <span style="color:red">connecter</span></p>
            </article>

            <article>
                <a href="https://github.com/zeroxis722-eng">attention si tu me clique dessus tu seras rediriger vers mon profil github !</a><br>
                <a href="https://github.com/zeroxis722-eng" target="_blank">mais si tu clique sur moi mon profil github s'afficheras sur une autre page hehe</a>
            </article>
        </section>
    </div>

<!--section avec un formulaire-->

    <div>
        <section>
            <article>
                <form>
                <br>
                    <label for="testnom">met ton nom laaaa -></label>
                    <input type="text" name="bigtestmdrr" id="testnom" placeholder="Met ton nom ici steeuuuuplais"><br>
                    
                    <label for="testpass">met ton mdp laaa -></label>
                    <input type="password" name="passwordtestmdrr" id="testpass" placeholder="mot de pass a 20 caractères" maxlength="16"><br>
                    
                    <input type="submit" value="Envoyer">
                    <br>
                </form>
            </article>

<!--ça c'est la liste déroulante avec des bouttons-->

            <article>
                <br>
                <select name="testselect">
                    <option value="option1">coucou</option>
                    <option value="option2">paolo</option>
                    <option value="option3">braga</option>
                    <option value="option4">bruuuuh</option>
                </select>
            </article>
            <article>
                <br>
                <button>Selem c'est moi le bouton</button>
            </article>
            <article>

<!--Donc là c'est des boutons radio-->

                <br>
                <p>Et la c'est des boutons radio pour choisir une boisson :</p>
            <input type ="radio" name="boisson" id="drink">
            <label for="drink">Water</label>
            <br>

            <input type="radio" name="boisson" id="coke">
            <label for="coke">Coke</label>
            <br>

            <input type="radio" name="boisson" id="sprite">
            <label for="sprite">Sprite</label>
            <br>
            <br>

            </article>
            <article>

<!--Donc là c'est des cases a cocher-->

                <p>Et la c'est des cases a cocher pour choisir des extras :</p>

            <input type="checkbox" name="extras" id="ice">
            <label for="ice">Ice</label>
            <br>

            <input type="checkbox" name="extras" id="lemon">
            <label for="lemon">Lemon</label>
            <br>

            <input type="checkbox" name="extras" id="sugar">
            <label for="sugar">Sugar</label>
            <br>
            <br>

            </article>
            <article>

                <!--La partie boutton mais pour que ça fonctionne faut qu'ils fassent partient du même article-->

                <button type="submit">Commander</button>
                <button type="reset">Annuler</button>

            </article>
        </section>
    </div>

<!--section avec une liste a puce liste-->

    <div>
        <section>
            <article>
                <h2>Donc maintenant je vais faire une liste de pourquoi c'est interessant le HTML !</h2></p>
            </article>
            <article>
                <ul>
                    <li>c'est super simple a apprendre</li>
                    <li>c'est super utile pour faire des sites web</li>
                    <li>on peut l'associer avec d'autres langages comme le CSS et le JavaScript pour faire des sites web plus complexes</li>
                    <li>c'est un langage de base pour le développement web</li>
                    <li>et en plus avec le logiciel que j'utilise il fait presque tout a ma place c'est fou !</li>
                </ul>
            </article>

            <article>
                <p style="text-align: center;">Nan franchement pour l'instant j'aime étudier le html<br> en plus c'est hyper simple à apprendre et ça à l'aire impressionant comme ça mais c'est que de la logique en fait genre faut juste apprendre les commandes et leurs fonctionnements mais une fois que tu rentres souvants le commandes ça devients plus simple en fait</p>
            </article>
        </section>
    </div>

<!--footer de la page (le bas de âge engros)-->

    <footer>
        <p style="text-align: center;"><i>derniere modification : 16/12/2025 a 16:58</i></p>
    </footer>
</body>
</html>
