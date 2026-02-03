
# Pre-Caching Models Before the Workshop

To avoid delays during the workshop, you need to pre-cache the AI model locally on your system. This only needs to be done once.

## Model to Cache

**Gemma 2 9B** - ~5-6 GB, 5-10 minutes to download

## Requirements

- Chrome/Chromium-based browser (Chrome, Edge, or Brave)
- ~10 GB free disk space
- Stable internet connection
- WebGPU support (Chrome 113+, Edge 113+)

## How to Pre-Cache the Model

Create an HTML file locally (e.g., `cache-models.html`) with this content:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cache AI Model</title>
    <style>
        body { font-family: Arial, sans-serif; max-width: 600px; margin: 50px auto; padding: 20px; }
        .status { padding: 10px; margin: 10px 0; border-radius: 4px; }
        .success { background: #d4edda; color: #155724; }
        .error { background: #f8d7da; color: #721c24; }
        .loading { background: #d1ecf1; color: #0c5460; }
        button { padding: 10px 20px; font-size: 16px; cursor: pointer; }
        progress { width: 100%; height: 30px; }
        .section { margin: 30px 0; padding: 20px; border: 1px solid #ddd; border-radius: 8px; }
        input { width: 100%; padding: 10px; margin: 10px 0; font-size: 14px; }
        .response { background: #f5f5f5; padding: 15px; border-radius: 4px; margin-top: 10px; white-space: pre-wrap; word-wrap: break-word; }
    </style>
</head>
<body>
    <h1>🤖 Cache Gemma 2 9B Model</h1>
    
    <div class="section">
        <h2>Step 1: Cache the Model</h2>
        <p>Click the button to pre-cache the model. This will take a few minutes.</p>
        
        <button onclick="cacheModel()">Start Caching</button>
        <div id="status"></div>
        <progress id="progress" style="display:none;"></progress>
    </div>

    <div class="section" id="test-section" style="display:none;">
        <h2>Step 2: Test the Model</h2>
        <p>Send a test prompt to verify the model is working correctly.</p>
        
        <input type="text" id="prompt" placeholder="Enter a test prompt..." value="What is the capital of France?">
        <button onclick="testModel()">Send Prompt</button>
        <div id="test-status"></div>
        <div id="response"></div>
    </div>

    <script type="module">
        let engine = null;

        window.cacheModel = async function() {
            const statusDiv = document.getElementById('status');
            const progressBar = document.getElementById('progress');
            
            statusDiv.innerHTML = '<div class="status loading">⏳ Initializing...</div>';
            progressBar.style.display = 'block';
            
            try {
                const { MLCEngine } = await import('https://cdn.jsdelivr.net/npm/@mlc-ai/web-llm@latest/lib/index.js');
                
                statusDiv.innerHTML = '<div class="status loading">📥 Initializing engine...</div>';
                
                engine = new MLCEngine({
                    initProgressCallback: (report) => {
                        statusDiv.innerHTML = `<div class="status loading">📥 ${report.text}</div>`;
                    }
                });
                
                // Load the model - this downloads and caches it
                statusDiv.innerHTML = '<div class="status loading">📥 Loading model (this may take several minutes)...</div>';
                
                await engine.reload('gemma-2-9b-it-q4f16_1-MLC');
                
                progressBar.style.display = 'none';
                statusDiv.innerHTML = '<div class="status success">✅ Model cached successfully! Ready for the workshop.</div>';
                
                // Show test section after successful caching
                document.getElementById('test-section').style.display = 'block';
                
            } catch (error) {
                progressBar.style.display = 'none';
                statusDiv.innerHTML = `<div class="status error">❌ Error: ${error.message}</div>`;
                console.error('Full error:', error);
            }
        };

        window.testModel = async function() {
            const prompt = document.getElementById('prompt').value;
            const testStatus = document.getElementById('test-status');
            const responseDiv = document.getElementById('response');
            
            if (!prompt.trim()) {
                testStatus.innerHTML = '<div class="status error">Please enter a prompt</div>';
                return;
            }

            if (!engine) {
                testStatus.innerHTML = '<div class="status error">Model not loaded. Please cache the model first.</div>';
                return;
            }

            testStatus.innerHTML = '<div class="status loading">⏳ Generating response...</div>';
            responseDiv.innerHTML = '';
            
            try {
                const response = await engine.chat.completions.create({
                    messages: [{ role: 'user', content: prompt }],
                });
                
                const content = response.choices[0].message.content;
                testStatus.innerHTML = '<div class="status success">✅ Response received!</div>';
                responseDiv.innerHTML = `<div class="response"><strong>Prompt:</strong> ${prompt}\n\n<strong>Response:</strong> ${content}</div>`;
                
            } catch (error) {
                testStatus.innerHTML = `<div class="status error">❌ Error: ${error.message}</div>`;
                console.error(error);
            }
        };
    </script>
</body>
</html>
```

## Steps to Pre-Cache and Test

### Option 1: Direct File Opening (Easiest)
1. **Copy the HTML code** from the section above
2. **Create a file** on your computer called `cache-models.html`
3. **Paste the code** into the file and save it
4. **Double-click the file** in your file explorer to open it in your default browser
   - Or drag the file into Chrome/Edge/Brave window

### Option 2: Using Command Line
1. **Save the HTML code** as `cache-models.html`
2. **Open terminal/command prompt** in the directory where you saved the file
3. **Run one of these commands**:
   - **Windows**: `start cache-models.html`
   - **Mac**: `open cache-models.html`
   - **Linux**: `xdg-open cache-models.html`

### Option 3: Using a Local Server (if you have Node.js)
1. **Save the HTML code** as `cache-models.html`
2. **Open terminal** in that directory
3. **Run**: `npx http-server` (or `npx serve`)
4. **Open** `http://localhost:8080` in your browser

### Once the HTML is Open
1. **Click "Start Caching"** - Begin downloading the model
2. **Wait for completion** - You'll see ✅ when the model is fully cached (5-10 minutes)
3. **Test the model** - A test section will appear where you can send a prompt and verify the model responds
4. **Verify** - Open DevTools (F12) → Application → Cache Storage to see the cached model files

## Verify Cached Model

After caching completes:
- **Chrome/Edge**: DevTools → Application → Cache Storage
- Look for entries starting with `mlc-` 
- Expected size: ~5-6 GB

## Troubleshooting

**WebGPU not supported?**
- Update Chrome/Edge to version 113 or later
- Use Edge or Brave browser if Chrome doesn't work

**Model not caching?**
- Check your internet connection
- Try a different browser (Chrome, Edge, Brave)
- Clear browser cache and try again

**Still having issues?**
- Contact the workshop organizers before the session

---

Once you see the ✅ confirmation, your model is cached and ready for the workshop!
