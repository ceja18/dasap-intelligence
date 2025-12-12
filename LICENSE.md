        background: #002626;
        color: #bfffff;
        box-shadow: 0 0 10px #003d3d inset;
    }

    button {
        padding: 12px 20px;
        font-size: 1.2em;
        border-radius: 10px;
        background: #00ffc8;
        border: none;
        cursor: pointer;
        margin-left: 10px;
        color: #003333;
        font-weight: bold;
        transition: 0.3s;
    }

    button:hover {
        background: #00eaff;
        transform: scale(1.05);
    }

    #respuesta {
        margin-top: 30px;
        width: 80%;
        margin-left: auto;
        margin-right: auto;
        background: rgba(0, 26, 26, 0.85);
        padding: 25px;
        border-radius: 15px;
        color: #bfffff;
        box-shadow: 0 0 20px #003d3d;
        text-align: left;
        font-size: 1.2em;
        min-height: 80px;
        display: none;
    }

    .typing {
        border-right: 2px solid #00ffc8;
        animation: typingCursor .7s infinite;
    }

    @keyframes typingCursor {
        0% { border-color: transparent; }
        50% { border-color: #00ffc8; }
        100% { border-color: transparent; }
    }
</style>
</head>
<body>

<h1>DASAP INTELLIGENCE 🤖✨</h1>

<img id="avatar" src="https://i.ibb.co/3WBH2Zd/robot.png" alt="avatar">

<div class="input-container">
    <input id="pregunta" type="text" placeholder="Hazme una pregunta...">
    <button onclick="responder()">Enviar</button>
</div>

<div id="respuesta"></div>

<script>
function responder() {
    const pregunta = document.getElementById("pregunta").value.trim();
    const respuestaBox = document.getElementById("respuesta");

    if (pregunta === "") return;

    respuestaBox.style.display = "block";
    respuestaBox.innerHTML = "<span class='typing'>Procesando...</span>";

    const respuestas = [
        "Interesante. Permíteme analizarlo...",
        "Déjame pensar un momento...",
        "Procesando tu solicitud...",
        "Buena pregunta. Aquí tienes la información...",
        "Estoy aquí para ayudarte. Veamos..."
    ];

    const respuestaFinal =
        respuestas[Math.floor(Math.random() * respuestas.length)] +
        "<br><br><strong>Respuesta:</strong> " +
        generarRespuestaIA(pregunta);

    setTimeout(() => {
        respuestaBox.innerHTML = respuestaFinal;
    }, 1200);
}

function generarRespuestaIA(texto) {
    const t = texto.toLowerCase();

    // NUEVA RESPUESTA: ¿cómo te llamas?
    if (t.includes("cómo te llamas") ||
        t.includes("tu nombre") ||
        t.includes("nombre") ||
        t.includes("quién eres") ||
        t.includes("como te llamas") ||
        t.includes("cual es tu nombre")) {

        return "Soy <strong>DASAP</strong>, creado por <strong>Dereck Ceja</strong>.";
    }

    if (t.includes("hola")) 
        return "¡Hola! ¿En qué puedo ayudarte? 😊";

    if (t.includes("ayuda"))
        return "Claro, dime específicamente qué necesitas y te apoyaré.";

    // Respuesta general
    return "Tu pregunta fue: «" + texto + "». Puedo ayudarte a analizarla si me das más detalles.";
}
</script>

</body>
</html>
