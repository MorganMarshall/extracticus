# AI Data Extractor

> Transform unstructured text into structured JSON using AI.  

AI Data Extractor is a **web-based application** that uses [Qwen3-0.6B-ONNX](https://github.com/onnx/onnx-community) with [transformers.js](https://xenova.github.io/transformers.js/) to extract structured data from natural language input. Its interface resembles a standard AI chat, but instead of free conversation, it focuses on **JSON data extraction**.  

---

## 🌟 Features

- **Modern chat-style interface** – familiar and intuitive for users.  
- **Real-time JSON extraction** – convert text into structured JSON.  
- **ONNX-based AI** – runs efficiently in the browser using transformers.js.  
- **Self-contained web app** – no backend required; everything runs client-side.  
- **Customizable prompts** – adjust extraction templates for different use cases.  

---

## 💻 Demo

*(Optional: Insert a GIF or screenshot of the app here.)*  

---

## 🚀 Getting Started

### **1. Clone the repository**
```bash
git clone https://github.com/morganmarshall/extracticus.git
cd extracticus
```

### **2. Add the Qwen3-0.6B-ONNX model**
Place the ONNX model files in the `models/` folder:  
```
data-extractor/
└─ models/Qwen3-0.6B-ONNX/
```

### **3. Open in a browser**
Open `index.html` in your favorite browser. No server required.  

---

## ⚙️ How It Works

1. User enters text in the chat interface.  
2. The AI model generates structured JSON from the input.  
3. JSON output is displayed in the chat interface.  
4. Developers can customize prompts to extract different types of data (e.g., names, emails, invoices, resumes).  

---

## 🛠 Built With

- [Qwen3-0.6B-ONNX](https://github.com/onnx/onnx-community) – AI language model.  
- [transformers.js](https://xenova.github.io/transformers.js/) – browser-based transformer inference.  
- HTML, CSS, JavaScript – for the front-end interface.  

---

## 💡 Usage Tips

- Customize the extraction prompt in `app.js` for different data templates.  
- Works entirely client-side; ideal for lightweight extraction tools.  
- Can be integrated into other web apps for automated data processing.  

---

## 📂 Project Structure

```
data-extractor/
├─ index.html       # Main UI
├─ style.css        # Styling
├─ app.js           # Logic & model interaction
├─ models/          # Qwen3-0.6B-ONNX model files
```

---

## ⚖️ License

This project is **MIT licensed** – feel free to use and adapt.  

---

## 🤝 Contributing

Contributions are welcome! Open an issue or submit a pull request for:

- Adding extraction templates  
- Improving UI/UX  
- Performance optimization for low-VRAM environments  
