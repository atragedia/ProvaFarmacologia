<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Simulado Completo de Farmacologia</title>

<style>
body {
font-family:'Segoe UI',Arial,sans-serif;
background:#f6f8fa;
color:#222;
margin:0;
padding:0;
}

.container {
max-width:900px;
margin:auto;
background:#fff;
box-shadow:0 2px 14px rgba(0,0,0,0.08);
border-radius:10px;
padding:30px 24px;
margin-top:36px;
margin-bottom:40px;
}

h1 {
text-align:center;
color:#117a8b;
}

button {
background:#117a8b;
color:#fff;
border:none;
padding:12px 24px;
border-radius:7px;
font-size:1.05rem;
margin:16px auto;
display:block;
cursor:pointer;
}

button:hover {
background:#0e606b;
}

.question-text {
font-size:1.15rem;
margin-bottom:20px;
color:#1b4f72;
line-height:1.6;
}

.options label {
display:block;
background:#f4f6f9;
padding:14px;
margin-bottom:12px;
border-radius:8px;
cursor:pointer;
line-height:1.5;
border:1px solid transparent;
}

.options label:hover {
border-color:#117a8b;
}

.feedback {
margin-top:18px;
font-weight:bold;
border-radius:6px;
padding:14px;
display:none;
line-height:1.5;
}

.correct {
background:#e9f7ef;
color:#155724;
border:1px solid #c3e6cb;
}

.incorrect {
background:#fdecea;
color:#7a1f1f;
border:1px solid #f5c6cb;
}

.timer {
text-align:center;
font-size:1rem;
margin-top:10px;
color:#555;
font-weight:bold;
}

.result-item {
background:#f9f9f9;
padding:12px;
border-radius:8px;
margin-bottom:14px;
line-height:1.5;
}
</style>
</head>

<body>

<div class="container" id="main">
<h1>Simulado de Farmacologia Geral</h1>

<p style="text-align:center;color:#555;">
Questões completas baseadas no PDF da prova original.<br>
O feedback de cada questão permanece por <strong>10 segundos</strong> antes da próxima pergunta.
</p>

<button id="start">Iniciar Simulado</button>
</div>

<script>

const data = [
{
text:`As reações de Fase 1 convertem moléculas lipofílicas em moléculas mais polares, introduzindo ou desmascarando um grupo funcional polar, como:`,
options:[{text:`CH3 ou CO2`,value:"a"},{text:`NaCl ou KCl`,value:"b"},{text:`Ácido sulfúrico ou glicose`,value:"c"},{text:`OH ou NH2`,value:"d"}],
correct:"d",
explanation:`As reações de fase 1 introduzem grupos funcionais polares como OH ou NH2, aumentando a polaridade do fármaco.`
},{
text:`As formas farmacêuticas líquidas são necessárias e muito empregadas na pediatria. Assinale a alternativa que define corretamente suspensão como forma farmacêutica.`,
options:[{text:`Preparações gasosas destinadas exclusivamente à administração pulmonar.`,value:"a"},{text:`Preparações exclusivamente oleosas utilizadas apenas por via intravenosa.`,value:"b"},{text:`Preparações sólidas compactadas utilizadas apenas por administração sublingual.`,value:"c"},{text:`Preparações geralmente líquidas, constituídas de um ou vários princípios sólidos sob a forma de finas partículas em meio dispersante. Suspensões são muito utilizadas por via oral e suspensões para administração parenteral. Apresentam-se geralmente prontas para o uso sendo capaz de aumentar ou prolongar a ação de medicamentos. Além das suspensões líquidas prontas, existem granulados ou pós apresentados em saches, possibilitando a obtenção fácil.`,value:"d"}],
correct:"d",
explanation:`Suspensões são preparações líquidas contendo partículas sólidas dispersas em meio líquido.`
},{
text:`São emulsões semissólidas contendo substância medicamentosa, dissolvida ou suspensa na fase aquosa ou oleosa. A desvantagem é que possuem efeitos mais lentos e intensos que as pomadas. Administração Tópica. Esta é a definição de qual forma farmacêutica.`,
options:[{text:`Cremes e géis.`,value:"a"},{text:`Pomadas hidrofóbicas.`,value:"b"},{text:`Drágeas gastrorresistentes.`,value:"c"},{text:`Cápsulas gelatinosas.`,value:"d"}],
correct:"a",
explanation:`Cremes e géis são formas farmacêuticas semissólidas usadas topicamente.`
},{
text:`Em relação ao metabolismo dos fármacos, assinale a alternativa correta.`,
options:[{text:`O metabolismo pré-sistêmico no fígado aumenta a biodisponibilidade de todos os fármacos quando administrados por via oral.`,value:"a"},{text:`A biotransformação sempre reduz a toxicidade do medicamento.`,value:"b"},{text:`Alguns produtos conjugados são eliminados pela bile, reativados no intestino e, depois, reabsorvidos.`,value:"c"},{text:`Todos os metabólitos produzidos pelo fígado são farmacologicamente inativos.`,value:"d"}],
correct:"c",
explanation:`Alguns conjugados sofrem circulação entero-hepática, sendo reativados e reabsorvidos.`
},{
text:`A rifampicina, um fármaco utilizado para o tratamento da tuberculose. Estudos demonstram que ela diminui de modo significativo a concentração plasmática dos inibidores de HIV protease. Esta diminuição de concentração dos inibidores de HIV protease acarreta diversas consequências no tratamento desta patologia. Mediante a esta informação assinale a alternativa que corresponde a ação da rifampicina sobre a metabolização dos inibidores de HIV protease.`,
options:[{text:`A rifampicina é um indutor enzimático. E com isso interfere na diminuição de concentração dos inibidores de HIV protease.`,value:"a"},{text:`A rifampicina aumenta a biodisponibilidade dos antivirais.`,value:"b"},{text:`A rifampicina atua como bloqueador da absorção intestinal dos antivirais.`,value:"c"},{text:`A rifampicina inibe totalmente o metabolismo hepático dos inibidores de protease.`,value:"d"}],
correct:"a",
explanation:`A rifampicina induz enzimas hepáticas, reduzindo a concentração plasmática de diversos fármacos.`
},{
text:`O fármaco deve ultrapassar várias membranas celulares até alcançar a circulação sistêmica. As membranas celulares são barreiras biológicas que inibem, de modo seletivo. As membranas são compostas, principalmente, de uma região lipídica, capaz de determinar as características de permeabilidade da membrana. Os fármacos podem atravessar as membranas celular por:`,
options:[{text:`Somente por transporte facilitado.`,value:"a"},{text:`Apenas por transporte ativo dependente de ATP.`,value:"b"},{text:`Transporte ativo. Transporte passivo e transporte facilitado.`,value:"c"},{text:`Exclusivamente por osmose simples.`,value:"d"}],
correct:"c",
explanation:`Os fármacos atravessam membranas por transporte ativo, passivo e facilitado.`
},{
text:`Qual das definições abaixo corresponde a difusão passiva?`,
options:[{text:`O fármaco necessita obrigatoriamente de proteína transportadora e gasto energético.`,value:"a"},{text:`O transporte ocorre apenas em presença de receptores celulares específicos.`,value:"b"},{text:`O fármaco se move da região de baixa concentração para alta concentração utilizando ATP.`,value:"c"},{text:`A força motora da absorção passiva de um fármaco é o gradiente de concentração através da membrana que separa dois compartimentos corporais. O fármaco se move da região de concentração alta para a de concentração baixa sem auxílio de transportador e sem gasto de energia.`,value:"d"}],
correct:"d",
explanation:`Na difusão passiva, o fármaco move-se a favor do gradiente sem gasto energético.`
},{
text:`Paracelso viveu de 1493-1541. Ele propôs ainda uma teoria chamada teoria das assinaturas, que afirmava que as plantas medicinais, incluindo as venenosas, eram medicamentos criados por Deus. Dentre seus estudos ele descreve a explicação adequada de um veneno. Assinale a alternativa correta sobre esta definição.`,
options:[{text:`“Os venenos somente causam dano quando administrados por via intravenosa”.`,value:"a"},{text:`“Substâncias naturais nunca podem ser consideradas venenos”.`,value:"b"},{text:`“Se quiserem explicar adequadamente o que é um veneno, o que, então, não é um veneno? Todas as coisas são veneno, e nada é sem veneno: somente a dosagem estabelece se algo deixa de ser veneno”.`,value:"c"},{text:`“Todo medicamento perde totalmente a toxicidade após metabolização hepática”.`,value:"d"}],
correct:"c",
explanation:`Paracelso estabeleceu que a dose é o principal fator que diferencia remédio de veneno.`
},{
text:`A ansiedade é um estado emocional sendo resultado de experiências vivenciadas, causados de um grau patológico quando desproporcional ou quando não existe um objeto específico ao qual se direcione. Qual é o mecanismo de ação dos benzodiazepínicos?`,
options:[{text:`Os benzodiazepínicos são moduladores alostéricos do GABA, aumentando a afinidade desse neurotransmissor pelo receptor GABAA e intensificando o influxo de Cl- para os neurônios.`,value:"a"},{text:`Inibem recaptação de serotonina exclusivamente.`,value:"b"},{text:`Bloqueiam diretamente receptores NMDA excitatórios.`,value:"c"},{text:`Ativam receptores adrenérgicos aumentando excitação neuronal.`,value:"d"}],
correct:"a",
explanation:`Benzodiazepínicos potencializam o efeito do GABA aumentando o influxo de cloro.`
},{
text:`Existe diversos tipos de formas farmacêuticas sólidas. Tais como comprimidos, cápsulas, drágeas, pastilha e supositório. Qual das opções abaixo é a definição de drágea?`,
options:[{text:`Pós inaláveis destinados ao trato respiratório.`,value:"a"},{text:`Formulações semissólidas aplicadas sobre mucosas.`,value:"b"},{text:`Medicamentos envolvidos por açúcares, gelatinas, gomas e outras substâncias, que visam proteger o princípio ativo da desintegração ao passar pelo conteúdo estomacal.`,value:"c"},{text:`Preparações líquidas utilizadas exclusivamente por via intravenosa.`,value:"d"}],
correct:"c",
explanation:`Drágeas possuem revestimento protetor envolvendo o comprimido.`
}
];

let current = 0;
let score = 0;
let answers = [];

const main = document.getElementById('main');

document.getElementById('start').onclick = showQuestion;

function showQuestion() {
const q = data[current];

main.innerHTML = `
<div class='question-text'>
<b>QUESTÃO ${current + 1}</b><br><br>
${q.text}
</div>

<div class='options'>
${q.options.map(o => `
<label>
<input type="radio" name="opt" value="${o.value}">
<b>${o.value.toUpperCase()})</b> ${o.text}
</label>
`).join('')}
</div>

<button id='check'>Responder</button>

<div class='feedback' id='fb'></div>
<div class='timer' id='timer'></div>
`;

document.getElementById('check').onclick = () => check(q);
}

function check(q) {
const selected = document.querySelector('input[name=opt]:checked');
const fb = document.getElementById('fb');

if(!selected) {
fb.textContent = 'Selecione uma alternativa.';
fb.className = 'feedback incorrect';
fb.style.display = 'block';
return;
}

const chosen = selected.value;

answers.push({
question:q.text,
chosen:chosen,
correct:q.correct,
explanation:q.explanation
});

if(chosen === q.correct) {
score++;
fb.className = 'feedback correct';
fb.innerHTML = `✅ Correto!<br><br>${q.explanation}`;
} else {
fb.className = 'feedback incorrect';
fb.innerHTML = `❌ Incorreto.<br><br>${q.explanation}<br><br>
<b>Alternativa correta:</b> ${q.correct.toUpperCase()}`;
}

fb.style.display = 'block';

let seconds = 10;
const timer = document.getElementById('timer');
timer.innerHTML = `Próxima questão em ${seconds} segundos...`;

const countdown = setInterval(() => {
seconds--;
timer.innerHTML = `Próxima questão em ${seconds} segundos...`;

if(seconds <= 0) {
clearInterval(countdown);
current++;

if(current < data.length) {
showQuestion();
} else {
showResult();
}
}
},1000);

}

function showResult() {

let html = `
<h1>Resultado Final</h1>

<p style="text-align:center;font-size:1.2rem;">
Você acertou <b>${score}</b> de <b>${data.length}</b> questões.
</p>

<div>
`;

answers.forEach((a,i)=>{
html += `
<div class='result-item'>
<b>Questão ${i+1}</b><br><br>

<b>Sua resposta:</b> ${a.chosen.toUpperCase()}<br>
<b>Resposta correta:</b> ${a.correct.toUpperCase()}<br><br>

${a.explanation}
</div>
`;
});

html += `
</div>

<button onclick="location.reload()">Refazer Simulado</button>
`;

main.innerHTML = html;

}

</script>
</body>
</html>
