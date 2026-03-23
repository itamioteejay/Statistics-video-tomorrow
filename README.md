<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mechatronics 300L CBT Portal</title>
    <style>
        :root {
            --primary: #2c3e50;
            --secondary: #3498db;
            --success: #27ae60;
            --danger: #e74c3c;
            --background: #f4f7f6;
            --card-bg: #ffffff;
        }
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--background);
            color: #333;
            line-height: 1.6;
            margin: 0;
            padding: 0;
        }
        header {
            background-color: var(--primary);
            color: white;
            padding: 20px 0;
            text-align: center;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }
        .container {
            max-width: 800px;
            margin: 30px auto;
            padding: 0 20px;
        }
        .question-card {
            background: var(--card-bg);
            border-radius: 8px;
            padding: 25px;
            margin-bottom: 20px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.05);
            border-left: 5px solid var(--secondary);
        }
        .question-text {
            font-size: 1.1em;
            font-weight: 600;
            margin-bottom: 15px;
        }
        .options {
            list-style-type: none;
            padding: 0;
        }
        .options li {
            margin-bottom: 10px;
        }
        .options label {
            display: flex;
            align-items: center;
            cursor: pointer;
            padding: 10px;
            border-radius: 5px;
            transition: background 0.3s;
            border: 1px solid #ddd;
        }
        .options label:hover {
            background: #f0f8ff;
        }
        .options input[type="radio"] {
            margin-right: 15px;
            transform: scale(1.2);
        }
        .btn-submit {
            display: block;
            width: 100%;
            background-color: var(--secondary);
            color: white;
            border: none;
            padding: 15px;
            font-size: 1.2em;
            border-radius: 8px;
            cursor: pointer;
            transition: background 0.3s;
            margin-top: 20px;
            margin-bottom: 50px;
        }
        .btn-submit:hover {
            background-color: #2980b9;
        }
        #results-container {
            display: none;
            background: var(--success);
            color: white;
            padding: 20px;
            border-radius: 8px;
            text-align: center;
            margin-bottom: 30px;
            font-size: 1.5em;
            font-weight: bold;
        }
        .hint-box {
            display: none;
            background-color: #fff3cd;
            color: #856404;
            padding: 15px;
            border-radius: 5px;
            margin-top: 15px;
            font-size: 0.9em;
            border-left: 4px solid #ffeeba;
        }
        .correct-answer {
            background-color: #d4edda !important;
            border-color: #c3e6cb !important;
        }
        .wrong-answer {
            background-color: #f8d7da !important;
            border-color: #f5c6cb !important;
        }
    </style>
</head>
<body>

<header>
    <h1>FUT MINNA CBT Portal</h1>
    <p>Mechatronics Engineering (300 Level) - Programming & Simulation Tools</p>
</header>

<div class="container">
    <div id="results-container"></div>
    <form id="quiz-form">
        <div id="quiz-container"></div>
        <button type="submit" class="btn-submit" id="submit-btn">Submit Exam</button>
    </form>
</div>

<script>
    // The Complete 40-Question Bank
    const questionBank = [
        // SECTION A
        { q: "Which feature of Google Colab most directly enables large-scale matrix computations in robotics simulations?", options: { A: "Markdown cells", B: "GPU acceleration", C: "Google Drive folders", D: "Text cells" }, answer: "B", hint: "Hint: Heavy computations like matrix math for robotics rely heavily on hardware acceleration to process data in parallel." },
        { q: "Why is Colab particularly suitable for mechatronics students working on machine learning models?", options: { A: "It supports only Python syntax", B: "It provides access to cloud-based hardware resources", C: "It eliminates debugging entirely", D: "It stores files locally" }, answer: "B", hint: "Hint: It removes the barrier of needing a high-end local PC by offering free cloud GPUs." },
        { q: "In Colab’s architecture, why is cell-based execution beneficial for control system modeling?", options: { A: "It reduces memory usage", B: "It allows stepwise debugging of variables", C: "It eliminates syntax errors", D: "It runs all code simultaneously" }, answer: "B", hint: "Hint: Running code cell by cell lets you test and verify specific parts of your model independently." },
        { q: "Which sequence correctly describes how to enable GPU in Colab?", options: { A: "File → Settings → GPU", B: "Runtime → Change runtime type → GPU", C: "Edit → Preferences → GPU", D: "Tools → Hardware → GPU" }, answer: "B", hint: "Hint: Hardware accelerators modify how the 'Runtime' behaves." },
        { q: "What is the primary limitation of Colab when used for long-term engineering simulations?", options: { A: "Lack of Python support", B: "Session timeouts", C: "No visualization tools", D: "No internet access" }, answer: "B", hint: "Hint: Cloud resources aren't infinite; Google disconnects idle or exceedingly long sessions." },
        { q: "Why is Colab considered a 'unified environment'?", options: { A: "It only runs Python", B: "It integrates code, text, and visualization", C: "It uses only local storage", D: "It avoids cloud computing" }, answer: "B", hint: "Hint: You can write a report, run code, and see graphs all in one single document." },
        { q: "What happens when a code cell is executed?", options: { A: "Entire notebook runs", B: "Only that cell executes independently", C: "System resets", D: "Code is deleted" }, answer: "B", hint: "Hint: Notebooks are designed for modular, isolated execution." },
        { q: "Which engineering task benefits MOST from TPU usage in Colab?", options: { A: "Text formatting", B: "File management", C: "Deep learning neural networks", D: "Basic arithmetic" }, answer: "C", hint: "Hint: Tensor Processing Units (TPUs) are specially designed by Google to accelerate neural network machine learning." },
        
        // SECTION B
        { q: "What is the biggest advantage of the zero-install Colab approach?", options: { A: "Faster CPU", B: "No need for Google account", C: "Immediate access without setup", D: "Local file storage" }, answer: "C", hint: "Hint: You can start coding straight from a browser without dealing with local environment configurations." },
        { q: "What folder is automatically created when using Colab via browser?", options: { A: "Python Projects", B: "My Drive Root", C: "Colab Notebooks", D: "Temp Files" }, answer: "C", hint: "Hint: Check your Google Drive; this specific folder acts as the default directory." },
        { q: "Which shortcut executes a cell and moves to the next?", options: { A: "Ctrl + Enter", B: "Shift + Enter", C: "Alt + Enter", D: "Tab + Enter" }, answer: "B", hint: "Hint: Ctrl+Enter runs and stays. Shift+Enter runs and progresses downward." },
        { q: "Why is this workflow useful in lab environments?", options: { A: "Requires powerful GPU", B: "Works without internet", C: "No installation restrictions", D: "Uses local RAM only" }, answer: "C", hint: "Hint: University labs often lock down admin rights, preventing software installation." },
        { q: "What is the role of Markdown cells?", options: { A: "Execute Python", B: "Store variables", C: "Provide formatted documentation", D: "Compile code" }, answer: "C", hint: "Hint: Markdown is a lightweight markup language for creating formatted text (like bolding, lists, and headers)." },
        { q: "Which menu is used to control execution order?", options: { A: "File", B: "Edit", C: "Runtime", D: "Insert" }, answer: "C", hint: "Hint: Running all cells or interrupting execution is handled in this menu." },
        { q: "What is a key feature of Colab’s storage behavior?", options: { A: "Manual save only", B: "Auto-save to Google Drive", C: "No saving", D: "Local disk storage" }, answer: "B", hint: "Hint: Just like Google Docs, your progress is automatically synced to the cloud." },
        { q: "Which feature supports version control integration?", options: { A: "Runtime", B: "Insert", C: "File → GitHub", D: "View" }, answer: "C", hint: "Hint: You can save directly to a repository via the File menu." },

        // SECTION C
        { q: "What is the key difference between Jupyter and Colab?", options: { A: "Language support", B: "Local vs cloud execution", C: "GUI interface", D: "Python version" }, answer: "B", hint: "Hint: Jupyter runs on your machine's hardware, while Colab runs on Google's servers." },
        { q: "Which command installs Jupyter Notebook?", options: { A: "install notebook", B: "pip install notebook", C: "python install notebook", D: "setup notebook" }, answer: "B", hint: "Hint: You use Python's standard package installer." },
        { q: "What is the default port for Jupyter Notebook?", options: { A: "8080", B: "3000", C: "8888", D: "5000" }, answer: "C", hint: "Hint: Look at the URL localhost:____ when Jupyter opens." },
        { q: "What is the biggest risk when using Jupyter?", options: { A: "GPU failure", B: "Manual saving required", C: "No Python support", D: "Limited libraries" }, answer: "B", hint: "Hint: Unlike cloud-based tools, if your computer crashes before you hit save, data might be lost." },
        { q: "Why is Jupyter preferred for hardware interfacing?", options: { A: "Faster internet", B: "Local device access", C: "Cloud GPU", D: "Auto-save" }, answer: "B", hint: "Hint: Cloud platforms can't easily connect to a microcontroller plugged into your laptop's USB port." },
        { q: "Which command launches Jupyter?", options: { A: "run notebook", B: "jupyter notebook", C: "start python", D: "open jupyter" }, answer: "B", hint: "Hint: It's a direct, two-word command executed in the terminal." },
        { q: "What happens if both arithmetic and print() are in same cell?", options: { A: "Both outputs show", B: "Only arithmetic shows", C: "Only print() output shows", D: "Error occurs" }, answer: "C", hint: "Hint: Jupyter only auto-outputs the *last* evaluated expression unless a print statement forces standard output." },
        { q: "Which export format is useful for engineering reports?", options: { A: ".exe", B: ".pdf", C: ".zip", D: ".bin" }, answer: "B", hint: "Hint: Professional reports are universally shared in this fixed-layout format." },

        // SECTION D
        { q: "What major problem does Anaconda solve?", options: { A: "Syntax errors", B: "Dependency conflicts", C: "Internet issues", D: "File corruption" }, answer: "B", hint: "Hint: Different projects need different versions of libraries. Anaconda keeps them separated." },
        { q: "What is the role of conda?", options: { A: "Code compiler", B: "Package & environment manager", C: "Visualization tool", D: "Debugger" }, answer: "B", hint: "Hint: It installs libraries and manages isolated workspaces." },
        { q: "Which version is lightweight?", options: { A: "Anaconda full", B: "Miniconda", C: "Jupyter", D: "Colab" }, answer: "B", hint: "Hint: The 'mini' version comes only with conda and Python, leaving out the 150+ pre-installed packages." },
        { q: "Why is Anaconda preferred for long-term projects?", options: { A: "Cloud storage", B: "Persistent environments", C: "No libraries", D: "Faster UI" }, answer: "B", hint: "Hint: You can reliably reproduce your exact software setup months or years later." },
        { q: "Which library is used for numerical computations?", options: { A: "pandas", B: "numpy", C: "matplotlib", D: "seaborn" }, answer: "B", hint: "Hint: Short for Numerical Python." },
        { q: "Which issue is common with pip installations?", options: { A: "Slow execution", B: "Version conflicts", C: "No GUI", D: "No internet" }, answer: "B", hint: "Hint: Pip installs packages globally by default, which can break older projects." },
        { q: "Why avoid adding Anaconda to PATH?", options: { A: "Reduces speed", B: "Causes Python conflicts", C: "Blocks GPU", D: "Deletes files" }, answer: "B", hint: "Hint: It can override other software that relies on your system's default Python installation." },
        { q: "Which feature improves reproducibility?", options: { A: "Auto-save", B: "Virtual environments", C: "Markdown", D: "GPU" }, answer: "B", hint: "Hint: By freezing specific package versions in isolated spaces, anyone can recreate your setup." },

        // SECTION E
        { q: "What is the correct installation order?", options: { A: "RStudio → R", B: "R → RStudio", C: "Both together", D: "None" }, answer: "B", hint: "Hint: RStudio is just an interface; it needs the underlying programming language installed first to function." },
        { q: "What does <- represent?", options: { A: "Comparison", B: "Assignment", C: "Function call", D: "Loop" }, answer: "B", hint: "Hint: In R, this is the traditional way to assign a value to a variable instead of an equals sign." },
        { q: "Which pane shows variables?", options: { A: "Console", B: "Source", C: "Environment", D: "Files" }, answer: "C", hint: "Hint: The top-right pane lists all data loaded into your current session." },
        { q: "What does c() do?", options: { A: "Compile code", B: "Combine values into vector", C: "Create function", D: "Clear memory" }, answer: "B", hint: "Hint: It stands for 'concatenate' or 'combine'." },
        { q: "What happens if you use = instead of <- incorrectly?", options: { A: "Faster execution", B: "Syntax confusion", C: "No output", D: "Program crash" }, answer: "B", hint: "Hint: While '=' sometimes works in R, it behaves differently inside function calls, leading to hard-to-find bugs." },
        { q: "Which function calculates standard deviation?", options: { A: "mean()", B: "var()", C: "sd()", D: "range()" }, answer: "C", hint: "Hint: It's a two-letter abbreviation for Standard Deviation." },
        { q: "Why must file paths use / instead of \\?", options: { A: "Windows limitation", B: "R syntax requirement", C: "GPU issue", D: "Memory error" }, answer: "B", hint: "Hint: In R strings, the backslash is an escape character (like \\n for new line)." },
        { q: "What does ??function do?", options: { A: "Runs code", B: "Searches help database", C: "Deletes function", D: "Installs package" }, answer: "B", hint: "Hint: Double question marks search the entire R documentation for the keyword." }
    ];

    // Fisher-Yates Shuffle Algorithm
    function shuffleArray(array) {
        for (let i = array.length - 1; i > 0; i--) {
            const j = Math.floor(Math.random() * (i + 1));
            [array[i], array[j]] = [array[j], array[i]];
        }
    }

    const quizContainer = document.getElementById('quiz-container');
    const quizForm = document.getElementById('quiz-form');
    const resultsContainer = document.getElementById('results-container');
    const submitBtn = document.getElementById('submit-btn');

    // Initialize Quiz
    function buildQuiz() {
        shuffleArray(questionBank);
        let htmlContent = '';

        questionBank.forEach((qObj, index) => {
            htmlContent += `
                <div class="question-card" id="card-${index}">
                    <div class="question-text">${index + 1}. ${qObj.q}</div>
                    <ul class="options">
                        <li><label id="label-${index}-A"><input type="radio" name="q${index}" value="A"> A. ${qObj.options.A}</label></li>
                        <li><label id="label-${index}-B"><input type="radio" name="q${index}" value="B"> B. ${qObj.options.B}</label></li>
                        <li><label id="label-${index}-C"><input type="radio" name="q${index}" value="C"> C. ${qObj.options.C}</label></li>
                        <li><label id="label-${index}-D"><input type="radio" name="q${index}" value="D"> D. ${qObj.options.D}</label></li>
                    </ul>
                    <div class="hint-box" id="hint-${index}">
                        <strong>Correct Answer: ${qObj.answer}</strong><br>
                        ${qObj.hint}
                    </div>
                </div>
            `;
        });
        quizContainer.innerHTML = htmlContent;
    }

    // Handle Submission
    quizForm.addEventListener('submit', function(e) {
        e.preventDefault();
        let score = 0;
        const total = questionBank.length;

        questionBank.forEach((qObj, index) => {
            const selectedOption = document.querySelector(`input[name="q${index}"]:checked`);
            const hintBox = document.getElementById(`hint-${index}`);
            const correctLabel = document.getElementById(`label-${index}-${qObj.answer}`);

            // Highlight the correct answer regardless of choice
            correctLabel.classList.add('correct-answer');

            if (selectedOption) {
                const userChoice = selectedOption.value;
                if (userChoice === qObj.answer) {
                    score++;
                } else {
                    // Highlight the wrong answer chosen by the user
                    const userLabel = document.getElementById(`label-${index}-${userChoice}`);
                    userLabel.classList.add('wrong-answer');
                }
            }

            // Disable all radio buttons to lock answers
            const radios = document.querySelectorAll(`input[name="q${index}"]`);
            radios.forEach(radio => radio.disabled = true);

            // Show hint
            hintBox.style.display = 'block';
        });

        // Display Final Score
        const percentage = Math.round((score / total) * 100);
        resultsContainer.innerHTML = `You scored ${score} out of ${total} (${percentage}%)`;
        resultsContainer.style.display = 'block';
        
        // Disable submit button and scroll to top
        submitBtn.disabled = true;
        submitBtn.style.backgroundColor = '#95a5a6';
        submitBtn.innerText = "Exam Submitted";
        window.scrollTo({ top: 0, behavior: 'smooth' });
    });

    // Start
    buildQuiz();
</script>

</body>
</html>
