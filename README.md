# 🎬 Proyecto 7 - Recomendador de Películas (como Netflix)


## 📋 ¿Qué hace este proyecto?

Si te gusta una película, te recomienda otras parecidas. Es exactamente lo que hace Netflix, Spotify o TikTok cuando te dice "te puede gustar".

## 📊 Datos

- **4 usuarios:** Iván, María, Carlos y Lucía
- **6 películas:** Rey León, Toy Story, Buscando a Nemo, Harry Potter, El Padrino, Titanic
- Notas del 1 al 5

## 🤖 Modelo

Usé **Similitud del Coseno (Cosine Similarity)**.
Mide cuánto se parecen dos películas según las notas que les pone la gente. 1.00 = idénticas, 0.00 = nada que ver.

## 💡 Resultados reales

**Si te gusta EL REY LEÓN:**
- Toy Story: **0.98**
- Buscando a Nemo: **0.96**

**Si te gusta HARRY POTTER:**
- El Padrino: **0.97**
- Titanic: **0.96**

El modelo descubrió solo 2 grupos: películas de dibujos y películas para mayores.

## 🛠️ Herramientas

- Python
- Pandas
- Scikit-learn (cosine_similarity)
- Google Colab

## ✅ Conclusión

Con solo las notas de 4 personas ya se puede recomendar. Imagina con millones de usuarios como Netflix: así es como saben qué ponerte en portada.

<img width="1100" height="550" alt="proyecto7_recomendador_animado" src="https://github.com/user-attachments/assets/e809f1b6-2b2a-484d-98d0-06949788c842" />

---
Autor: Iván Martín - Científico de Datos
