<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Flask projekto diegimas i Render</h1>
<hr>
<h2>Žingsnis 1 – Flask projekto paruošimas</h2>
<h3>1.1 Sukurk projekto aplanką ir failus</h3>
<pre><code class="language-bash">mkdir mano_flask_projektas
cd mano_flask_projektas
python -m venv env
source env/bin/activate  # Windows: env\Scripts\activate
pip install Flask gunicorn
</code></pre>
<p>Sukurk failą <code inline="">app.py</code> su turiniu:</p>
<pre><code class="language-python">from flask import Flask, render_template

app = Flask(__name__)

@app.route('/')
def home():
    return render_template('index.html')

if __name__ == '__main__':
    app.run()
</code></pre>
<p>Sukurk aplanką <code inline="">templates/</code> ir failą <code inline="">index.html</code>:</p>
<pre><code class="language-html">&lt;!DOCTYPE html&gt;
&lt;html&gt;
&lt;head&gt;&lt;title&gt;Flask veikia&lt;/title&gt;&lt;/head&gt;
&lt;body&gt;
    &lt;h1&gt;Sveiki! Flask aplikacija veikia!&lt;/h1&gt;
&lt;/body&gt;
&lt;/html&gt;
</code></pre>
<hr>
<h2>Žingsnis 2 – Paruošk diegimui reikalingus failus</h2>
<h3>2.1 <code inline="">requirements.txt</code></h3>
<pre><code class="language-bash">pip freeze &gt; requirements.txt
</code></pre>
<h3>2.2 <code inline="">Procfile</code> (be plėtinio)</h3>
<pre><code>web: gunicorn app:app
</code></pre>
<h3>2.3 <code inline="">runtime.txt</code></h3>
<pre><code>python-3.11.6
</code></pre>
<hr>
<h2>Žingsnis 3 – Git ir GitHub</h2>
<pre><code class="language-bash">git init
git add .
git commit -m "Pradinis Flask projektas"
git remote add origin https://github.com/tavovartotojas/projektas.git
git push -u origin master
</code></pre>
<p><code inline="">.gitignore</code>:</p>
<pre><code>env/
__pycache__/
*.pyc
*.sqlite3
</code></pre>
<hr>
<h2>Žingsnis 4 – Projekto diegimas į Render</h2>
<ol>
<li>
<p>Nueik į <a href="https://render.com/">https://render.com</a> ir prisijunk per GitHub.</p>
</li>
<li>
<p>Spausk "New +" &gt; "Web Service"</p>
</li>
<li>
<p>Pasirink savo GitHub repozitoriją</p>
</li>
<li>
<p>Nustatyk:</p>
</li>
</ol>

Parametras | Reikšmė
-- | --
Build Command | pip install -r requirements.txt
Start Command | gunicorn app:app
Environment | Python
Branch | master/main


<hr></body></html><!--EndFragment-->
</body>
</html># Flask projekto diegimas ǐ Render

---

## Žingsnis 1 – Flask projekto paruošimas

### 1.1 Sukurk projekto aplanką ir failus

```bash
mkdir mano_flask_projektas
cd mano_flask_projektas
python -m venv env
source env/bin/activate  # Windows: env\Scripts\activate
pip install Flask gunicorn
```

Sukurk failą `app.py` su turiniu:

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route('/')
def home():
    return render_template('index.html')

if __name__ == '__main__':
    app.run()
```

Sukurk aplanką `templates/` ir failą `index.html`:

```html
<!DOCTYPE html>
<html>
<head><title>Flask veikia</title></head>
<body>
    <h1>Sveiki! Flask aplikacija veikia!</h1>
</body>
</html>
```

---

## Žingsnis 2 – Paruošk diegimui reikalingus failus

### 2.1 `requirements.txt`

```bash
pip freeze > requirements.txt
```

### 2.2 `Procfile` (be plėtinio)

```
web: gunicorn app:app
```

### 2.3 `runtime.txt`

```
python-3.11.6
```

---

## Žingsnis 3 – Git ir GitHub

```bash
git init
git add .
git commit -m "Pradinis Flask projektas"
git remote add origin https://github.com/tavovartotojas/projektas.git
git push -u origin master
```

`.gitignore`:

```
env/
__pycache__/
*.pyc
*.sqlite3
```

---

## Žingsnis 4 – Projekto diegimas į Render

1. Nueik į https://render.com/ ir prisijunk per GitHub.
2. Spausk "New +" > "Web Service"
3. Pasirink savo GitHub repozitoriją
4. Nustatyk:

| Parametras        | Reikšmė                                              |
|-------------------|-----------------------------------------------------------|
| Build Command     | `pip install -r requirements.txt`                         |
| Start Command     | `gunicorn app:app`                                        |
| Environment       | Python                                                   |
| Branch            | master/main                                              |

5. Spausk "Create Web Service".

---

## Žingsnis 5 – Rezultatas

Po kelių minučių Render sukurs veikiantį URL, pvz.:

```
https://mano-flask-projektas.onrender.com
```

Tavo Flask aplikacija veikia!

---

## Papildoma: slapti kintamieji naudojant .env

1. Įidiek:

```bash
pip install python-dotenv
```

2. Sukurk `.env`:

```
SECRET_KEY=labai_slapta
```

3. `app.py`:

```python
from dotenv import load_dotenv
import os

load_dotenv()
app.secret_key = os.getenv("SECRET_KEY")
```

4. Render platformoje pridėk `Environment > Add Environment Variable`: `SECRET_KEY`.

---

## Santrauka failų

| Failas         | Paskirtis                             |
|----------------|----------------------------------------|
| `app.py`       | Flask serverio paleidimas              |
| `templates/`   | HTML šablonai                        |
| `requirements.txt` | Reikalingi Python paketai           |
| `Procfile`     | Startavimo instrukcija Render         |
| `runtime.txt`  | Python versijos nurodymas              |
| `.env`         | Slaptų reikšmių saugojimas         |

---