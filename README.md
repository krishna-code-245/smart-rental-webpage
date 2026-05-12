<!DOCTYPE html>
<html lang="en">

<head>

    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>AI Smart Property Investment Advisor</title>

    <style>

        *{
            margin:0;
            padding:0;
            box-sizing:border-box;
            font-family:Arial, sans-serif;
        }

        body{
            background:#0f172a;
            color:white;
            min-height:100vh;
            display:flex;
            justify-content:center;
            align-items:center;
            padding:40px;
        }

        .container{
            width:100%;
            max-width:900px;
            background:#1e293b;
            padding:40px;
            border-radius:20px;
            box-shadow:0 0 20px rgba(0,0,0,0.5);
        }

        h1{
            text-align:center;
            color:#38bdf8;
            margin-bottom:20px;
        }

        p{
            text-align:center;
            color:#cbd5e1;
            margin-bottom:30px;
        }

        .grid{
            display:grid;
            grid-template-columns:1fr 1fr;
            gap:20px;
        }

        .input-group{
            display:flex;
            flex-direction:column;
        }

        label{
            margin-bottom:8px;
            color:#cbd5e1;
        }

        input{
            padding:14px;
            border:none;
            border-radius:10px;
            background:#334155;
            color:white;
            font-size:16px;
        }

        button{
            margin-top:30px;
            width:100%;
            padding:16px;
            background:#38bdf8;
            border:none;
            border-radius:12px;
            font-size:18px;
            font-weight:bold;
            cursor:pointer;
        }

        button:hover{
            background:#0ea5e9;
        }

        @media(max-width:768px){

            .grid{
                grid-template-columns:1fr;
            }

        }

    </style>

</head>

<body>

    <div class="container">

        <h1>AI Smart Property Investment Advisor</h1>

        <p>
            Predict property prices using Artificial Intelligence
        </p>

        <!-- CONNECT TO RENDER BACKEND -->

        <form
            action="https://YOUR-RENDER-URL.onrender.com/predict"
            method="POST"
        >

            <div class="grid">

                <div class="input-group">

                    <label>Overall Quality</label>

                    <input
                        type="number"
                        name="OverallQual"
                        required
                    >

                </div>

                <div class="input-group">

                    <label>Living Area Sqft</label>

                    <input
                        type="number"
                        name="GrLivArea"
                        required
                    >

                </div>

                <div class="input-group">

                    <label>Garage Capacity</label>

                    <input
                        type="number"
                        name="GarageCars"
                        required
                    >

                </div>

                <div class="input-group">

                    <label>Basement Sqft</label>

                    <input
                        type="number"
                        name="TotalBsmtSF"
                        required
                    >

                </div>

                <div class="input-group">

                    <label>Bathrooms</label>

                    <input
                        type="number"
                        name="FullBath"
                        required
                    >

                </div>

                <div class="input-group">

                    <label>Year Built</label>

                    <input
                        type="number"
                        name="YearBuilt"
                        required
                    >

                </div>

            </div>

            <button type="submit">
                Analyze Property
            </button>

        </form>

    </div>

</body>

</html>
