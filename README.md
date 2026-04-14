# AI-Powered-Food-Nutrition-Estimation-from-Images
AI-powered nutrition estimation system using deep learning to predict ingredients, calories, and macronutrients from food images (based on the Nutrition5k dataset).


# 🍽️ Nutrition AI: Food Image → Ingredients & Nutrition Prediction

An end-to-end **deep learning system** that analyzes food images to automatically:

* 🧩 Identify **ingredients** (multi-label classification)
* 🔢 Estimate **calories**
* 🧪 Predict **macronutrients** (protein, fat, carbohydrates)

Built using **TensorFlow / Keras** and trained on the **Nutrition5k Dataset**.

---

## 🚀 Project Overview

Manual food logging is tedious and inaccurate. This project solves that by building an **AI-powered nutrition assistant** that:

1. Takes a food image as input
2. Learns ingredient composition
3. Predicts total nutritional values

This enables **automated dietary tracking** for real-world applications like:

* 📱 Nutrition apps
* 🏥 Health monitoring systems
* 🧠 Smart diet assistants

---

## 🧠 Problem Formulation

This is a **multi-task learning problem**:

### 1. Ingredient Prediction (Multi-Label Classification)

* Each dish contains **multiple ingredients**
* Output: multi-hot encoded vector
* Activation: `sigmoid`
* Loss: `binary_crossentropy`

---

### 2. Nutrition Estimation (Regression)

* Predict:

  * Calories
  * Protein
  * Fat
  * Carbohydrates

* Loss: `Mean Squared Error (MSE)`

---

## 🏗️ Model Architecture

* Backbone: **MobileNetV2 (Transfer Learning)**
* Head:

  * Ingredient classifier
  * Calories regressor
  * Nutrients regressor

### Key Features:

* ✅ Transfer learning (ImageNet weights)
* ✅ Fine-tuning for improved performance
* ✅ Multi-task learning setup
* ✅ Data augmentation
* ✅ tf.data pipeline for efficiency

---

## 📂 Dataset

This project uses the **Nutrition5k Dataset**, which provides:

* 🍽 Food images (top-down view)
* 🧩 Ingredient annotations
* 🔢 Total calories
* 🧪 Macronutrient values

⚠️ Note:

* The dataset does **NOT** contain food category labels (e.g., pizza, burger)
* We use **ingredient-based labeling instead**

---

## ⚙️ Installation & Setup

### 1. Clone Repository

```bash
git clone https://github.com/your-username/nutrition-ai.git
cd nutrition-ai
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run in Google Colab (Recommended)

The dataset is large — use Colab for faster setup:

* Direct download via `gsutil`
* GPU acceleration

---

## ▶️ Usage

Run the full pipeline:

```bash
python main.py
```

Or open the Colab notebook and execute the **single-cell pipeline**.

---

## 📊 Evaluation Metrics

### Ingredient Prediction:

* ✅ F1 Score
* ✅ Precision
* ✅ Recall

### Nutrition Prediction:

* ✅ Mean Absolute Error (MAE)
* ✅ Mean Squared Error (MSE)

---

## 📈 Training Visualization

The project includes:

* 📉 Training vs Validation accuracy curves
* 📊 Overfitting detection
* 🔍 Performance monitoring

---

## 🔍 Inference Example

```python
predict_image("sample_food.png")
```

### Output:

```json
{
  "ingredients": ["rice", "chicken", "broccoli"],
  "calories": 520.3,
  "protein": 35.2,
  "fat": 12.1,
  "carbs": 65.4
}
```

---

## 🔥 Key Improvements Over Naive Approaches

| Approach               | Issue             | Fix           |
| ---------------------- | ----------------- | ------------- |
| Dish ID Classification | No generalization | ❌ Removed     |
| 3000+ Classes          | Sparse learning   | ❌ Avoided     |
| Ingredient Modeling    | Missing           | ✅ Implemented |
| Multi-task Learning    | Misaligned        | ✅ Corrected   |

---

## 🚀 Future Improvements

* 🔥 Attention mechanisms (CBAM / Transformers)
* 📊 Advanced visualization dashboards (Plotly)
* 🌐 Deployment via Streamlit / FastAPI
* ⚡ Model optimization (TensorFlow Lite)
* 🧠 Ingredient hierarchy modeling

---

## 🛠️ Tech Stack

* Python
* TensorFlow / Keras
* NumPy / Pandas
* Scikit-learn
* Matplotlib

---

## 📌 Author

**Kanyi**
Computer Science | AI & Machine Learning

---

## ⭐ Contributing

Contributions are welcome!

* Fork the repo
* Create a feature branch
* Submit a pull request

---

## 📜 License

This project is licensed under the MIT License.

---

## 🙌 Acknowledgements

* Nutrition5k dataset creators
* TensorFlow & Keras community

---

> 💡 *Building intelligent systems for smarter nutrition tracking.*
