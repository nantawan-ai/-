<html lang="th">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>

<title>กิจกรรมชีววิทยา ม.4 : ลักษณะทางพันธุกรรม</title>

<style>
    *{
        margin:0;
        padding:0;
        box-sizing:border-box;
        font-family: "Sarabun", sans-serif;
    }

    body{
        background: linear-gradient(135deg,#dff6ff,#f6fbff);
        color:#333;
    }

    header{
        background:#1565c0;
        color:white;
        padding:30px;
        text-align:center;
        box-shadow:0 4px 10px rgba(0,0,0,0.2);
    }

    header h1{
        margin-bottom:10px;
    }

    .container{
        width:90%;
        max-width:1000px;
        margin:30px auto;
    }

    .card{
        background:white;
        border-radius:16px;
        padding:25px;
        margin-bottom:25px;
        box-shadow:0 4px 12px rgba(0,0,0,0.1);
    }

    h2{
        color:#1565c0;
        margin-bottom:15px;
    }

    .highlight{
        background:#e3f2fd;
        padding:15px;
        border-left:6px solid #1565c0;
        border-radius:10px;
        margin-top:10px;
    }

    .question{
        margin:25px 0;
        padding:20px;
        background:#f8fbff;
        border-radius:12px;
    }

    .question p{
        font-weight:bold;
        margin-bottom:10px;
    }

    label{
        display:block;
        margin:8px 0;
        cursor:pointer;
    }

    button{
        background:#1565c0;
        color:white;
        border:none;
        padding:12px 25px;
        border-radius:10px;
        font-size:16px;
        cursor:pointer;
        transition:0.3s;
    }

    button:hover{
        background:#0d47a1;
        transform:scale(1.03);
    }

    #result{
        margin-top:20px;
        font-size:22px;
        font-weight:bold;
    }

    .correct{
        color:green;
    }

    .wrong{
        color:red;
    }

    table{
        width:100%;
        border-collapse:collapse;
        margin-top:15px;
    }

    table th, table td{
        border:1px solid #ccc;
        padding:10px;
        text-align:center;
    }

    table th{
        background:#1565c0;
        color:white;
    }

    footer{
        text-align:center;
        background:#1565c0;
        color:white;
        padding:15px;
        margin-top:30px;
    }

    .badge{
        display:inline-block;
        padding:8px 15px;
        border-radius:30px;
        background:#1976d2;
        color:white;
        margin-top:10px;
    }

</style>
</head>

<body>

<header>
    <h1>กิจกรรมชีววิทยา ม.4</h1>
    <h2>เรื่อง ลักษณะทางพันธุกรรม (Genetics)</h2>
    <p>ศึกษาเกี่ยวกับยีน การถ่ายทอดลักษณะ และกฎของเมนเดล</p>
</header>

<div class="container">

    <!-- เนื้อหา -->
    <div class="card">
        <h2>📘 ความรู้เบื้องต้น</h2>

        <div class="highlight">
            ลักษณะทางพันธุกรรม คือ ลักษณะที่ถ่ายทอดจากพ่อแม่ไปสู่ลูกผ่าน “ยีน”
            เช่น สีตา กรุ๊ปเลือด ลักยิ้ม และลักษณะเส้นผม
        </div>

        <table>
            <tr>
                <th>คำศัพท์</th>
                <th>ความหมาย</th>
            </tr>

            <tr>
                <td>Gene (ยีน)</td>
                <td>หน่วยควบคุมลักษณะทางพันธุกรรม</td>
            </tr>

            <tr>
                <td>Dominant Trait</td>
                <td>ลักษณะเด่น</td>
            </tr>

            <tr>
                <td>Recessive Trait</td>
                <td>ลักษณะด้อย</td>
            </tr>

            <tr>
                <td>Genotype</td>
                <td>ชุดยีนของสิ่งมีชีวิต</td>
            </tr>

            <tr>
                <td>Phenotype</td>
                <td>ลักษณะที่แสดงออก</td>
            </tr>
        </table>
    </div>

    <!-- กิจกรรม -->
    <div class="card">
        <h2>🧪 กิจกรรมตอบคำถาม</h2>

        <!-- ข้อ 1 -->
        <div class="question">
            <p>1. ข้อใดเป็นลักษณะทางพันธุกรรม?</p>

            <label>
                <input type="radio" name="q1" value="0">
                ความสามารถในการเล่นกีฬา
            </label>

            <label>
                <input type="radio" name="q1" value="1">
                กรุ๊ปเลือด
            </label>

            <label>
                <input type="radio" name="q1" value="0">
                การพูดภาษาอังกฤษ
            </label>
        </div>

        <!-- ข้อ 2 -->
        <div class="question">
            <p>2. หาก T เป็นลักษณะสูง (เด่น) และ t เป็นลักษณะเตี้ย (ด้อย)
                จีโนไทป์ใดแสดงลักษณะ “สูง”?</p>

            <label>
                <input type="radio" name="q2" value="1">
                TT และ Tt
            </label>

            <label>
                <input type="radio" name="q2" value="0">
                tt เท่านั้น
            </label>

            <label>
                <input type="radio" name="q2" value="0">
                ไม่มีข้อถูก
            </label>
        </div>

        <!-- ข้อ 3 -->
        <div class="question">
            <p>3. บุคคลที่มีจีโนไทป์ tt จะแสดงลักษณะใด?</p>

            <label>
                <input type="radio" name="q3" value="0">
                ลักษณะเด่น
            </label>

            <label>
                <input type="radio" name="q3" value="1">
                ลักษณะด้อย
            </label>

            <label>
                <input type="radio" name="q3" value="0">
                แสดงทั้งเด่นและด้อย
            </label>
        </div>

        <!-- ข้อ 4 -->
        <div class="question">
            <p>4. นักวิทยาศาสตร์ที่ศึกษาเรื่องพันธุกรรมคือใคร?</p>

            <label>
                <input type="radio" name="q4" value="1">
                Gregor Mendel
            </label>

            <label>
                <input type="radio" name="q4" value="0">
                Charles Darwin
            </label>

            <label>
                <input type="radio" name="q4" value="0">
                Louis Pasteur
            </label>
        </div>

        <button onclick="checkAnswers()">ตรวจคำตอบ</button>

        <div id="result"></div>

    </div>

    <!-- เกมสุ่มพันธุกรรม -->
    <div class="card">
        <h2>🎲 จำลองการถ่ายทอดลักษณะทางพันธุกรรม</h2>

        <p>
            กดปุ่มเพื่อสุ่มจีโนไทป์ของลูกจากพ่อแม่ที่มีจีโนไทป์ Tt × Tt
        </p>

        <br>

        <button onclick="randomGenetics()">
            สุ่มลักษณะลูก
        </button>

        <div id="geneticResult" style="margin-top:20px;font-size:22px;"></div>
    </div>

</div>

<footer>
    จัดทำเพื่อการเรียนรู้วิชาชีววิทยา ระดับชั้นมัธยมศึกษาปีที่ 4
</footer>

<script>

function checkAnswers(){

    let score = 0;

    const answers = ["q1","q2","q3","q4"];

    answers.forEach(q => {
        const checked = document.querySelector(`input[name="${q}"]:checked`);

        if(checked){
            score += parseInt(checked.value);
        }
    });

    const result = document.getElementById("result");

    let message = "";
    let className = "";

    if(score === 4){
        message = "ยอดเยี่ยม! คุณได้ 4/4 คะแนน 🏆";
        className = "correct";
    }
    else if(score >= 2){
        message = "ดีมาก! คุณได้ " + score + "/4 คะแนน 👍";
        className = "correct";
    }
    else{
        message = "คุณได้ " + score + "/4 คะแนน 📘 ลองทบทวนอีกครั้ง";
        className = "wrong";
    }

    result.className = className;
    result.innerHTML = message;
}

function randomGenetics(){

    const genes = ["T","t"];

    const parent1 = genes[Math.floor(Math.random()*2)];
    const parent2 = genes[Math.floor(Math.random()*2)];

    const child = parent1 + parent2;

    let phenotype = "";

    if(child.includes("T")){
        phenotype = "ลักษณะเด่น (สูง)";
    }else{
        phenotype = "ลักษณะด้อย (เตี้ย)";
    }

    document.getElementById("geneticResult").innerHTML =
        `
        <div class="badge">
            จีโนไทป์ของลูก : ${child}
        </div>
        <br><br>
        ผลลัพธ์ : ${phenotype}
        `;
}

</script>

</body>
</html>
