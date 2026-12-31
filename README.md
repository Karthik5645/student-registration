# student-registration

<!DOCTYPE html>
<html>
<head>
    <title>Scient Student Portal</title>

    <style>

        * {
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            margin: 0;
            min-height: 100vh;
            padding: 30px 15px;
            overflow-x: hidden;

            background: linear-gradient(
                135deg,
                #001f4d,
                #0077b6,
                #00b4d8,
                #48cae4
            );

            background-size: 300% 300%;
            animation: liquidBackground 10s ease infinite;
        }

        @keyframes liquidBackground {
            0% {
                background-position: 0% 50%;
            }

            50% {
                background-position: 100% 50%;
            }

            100% {
                background-position: 0% 50%;
            }
        }

        /* Floating Bubbles */

        .bubbles {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            overflow: hidden;
            pointer-events: none;
            z-index: 0;
        }

        .bubble {
            position: absolute;
            bottom: -100px;
            border-radius: 50%;

            background: rgba(255, 255, 255, 0.18);

            border: 1px solid rgba(255, 255, 255, 0.5);

            box-shadow:
                inset 5px 5px 15px rgba(255,255,255,0.3),
                0 0 15px rgba(255,255,255,0.15);

            animation: floatBubble 12s infinite ease-in;
        }

        .bubble:nth-child(1) {
            left: 5%;
            width: 50px;
            height: 50px;
            animation-duration: 10s;
        }

        .bubble:nth-child(2) {
            left: 15%;
            width: 25px;
            height: 25px;
            animation-duration: 14s;
            animation-delay: 2s;
        }

        .bubble:nth-child(3) {
            left: 85%;
            width: 65px;
            height: 65px;
            animation-duration: 13s;
        }

        .bubble:nth-child(4) {
            left: 95%;
            width: 30px;
            height: 30px;
            animation-duration: 9s;
            animation-delay: 3s;
        }

        .bubble:nth-child(5) {
            left: 75%;
            width: 40px;
            height: 40px;
            animation-duration: 15s;
            animation-delay: 1s;
        }

        .bubble:nth-child(6) {
            left: 2%;
            width: 70px;
            height: 70px;
            animation-duration: 16s;
            animation-delay: 4s;
        }

        .bubble:nth-child(7) {
            left: 90%;
            width: 20px;
            height: 20px;
            animation-duration: 11s;
            animation-delay: 5s;
        }

        .bubble:nth-child(8) {
            left: 25%;
            width: 35px;
            height: 35px;
            animation-duration: 12s;
            animation-delay: 6s;
        }

        @keyframes floatBubble {
            0% {
                transform: translateY(0) translateX(0);
                opacity: 0;
            }

            20% {
                opacity: 0.8;
            }

            50% {
                transform: translateY(-50vh) translateX(30px);
            }

            100% {
                transform: translateY(-110vh) translateX(-20px);
                opacity: 0;
            }
        }

        /* Main Container */

        .container {
            position: relative;
            z-index: 1;

            width: 450px;
            max-width: 100%;
            margin: 30px auto;

            padding: 30px;

            background: rgba(255, 255, 255, 0.20);

            backdrop-filter: blur(15px);
            -webkit-backdrop-filter: blur(15px);

            border: 1px solid rgba(255, 255, 255, 0.45);

            border-radius: 20px;

            box-shadow:
                0 8px 32px rgba(0, 0, 0, 0.25),
                inset 0 0 15px rgba(255,255,255,0.15);
        }

        h2 {
            text-align: center;
            color: white;
            font-size: 24px;
            text-shadow: 2px 2px 5px #003366;
            margin-bottom: 15px;
        }

        /* Marquee */

        marquee {
            display: block;
            width: 100%;
            color: #ffffff;
            font-weight: bold;
            font-size: 19px;
            text-shadow: 1px 1px 5px #003366;
            margin-bottom: 25px;
        }

        /* Form Fields */

        .form-group {
            margin-bottom: 18px;
        }

        label {
            font-weight: bold;
            color: white;
            display: block;
            margin-bottom: 8px;
        }

        input[type="text"],
        input[type="password"],
        input[type="date"],
        select,
        textarea {

            width: 100%;
            padding: 12px;

            border: 1px solid rgba(255,255,255,0.7);

            border-radius: 8px;

            background: rgba(255,255,255,0.85);

            color: #003366;

            font-size: 14px;

            outline: none;

            transition: 0.3s;
        }

        input:focus,
        select:focus,
        textarea:focus {
            border-color: #ffffff;

            box-shadow: 0 0 12px rgba(255,255,255,0.8);

            background: white;
        }

        input::placeholder,
        textarea::placeholder {
            color: #567;
        }

        /* Gender */

        .gender {
            margin-bottom: 18px;
        }

        .gender label {
            display: inline-block;
            font-weight: normal;
            margin-right: 10px;
        }

        .gender input {
            cursor: pointer;
        }

        /* Buttons */

        .buttons {
            text-align: center;
            margin-top: 22px;
        }

        input[type="submit"],
        input[type="reset"],
        button {

            padding: 11px 22px;

            border: none;

            border-radius: 25px;

            color: white;

            font-size: 15px;

            font-weight: bold;

            cursor: pointer;

            margin: 5px;

            transition: 0.3s;
        }

        input[type="submit"],
        button {
            background: linear-gradient(
                135deg,
                #005bea,
                #00c6fb
            );
        }

        input[type="reset"] {
            background: linear-gradient(
                135deg,
                #ff416c,
                #ff4b2b
            );
        }

        input[type="submit"]:hover,
        button:hover {
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
        }

        input[type="reset"]:hover {
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
        }

        /* Links */

        .link {
            text-align: center;
            margin-top: 20px;
            color: white;
        }

        .link a {
            color: #ffffff;
            font-weight: bold;
            text-decoration: underline;
            cursor: pointer;
        }

        .link a:hover {
            color: #003366;
        }

        /* Hide Pages */

        .hidden {
            display: none;
        }

        /* Responsive */

        @media screen and (max-width: 500px) {

            body {
                padding: 10px;
            }

            .container {
                width: 100%;
                padding: 22px;
                margin: 20px auto;
            }

            h2 {
                font-size: 21px;
            }

        }

    </style>
</head>

<body>

    <!-- FLOATING BUBBLES -->

    <div class="bubbles">

        <div class="bubble"></div>
        <div class="bubble"></div>
        <div class="bubble"></div>
        <div class="bubble"></div>
        <div class="bubble"></div>
        <div class="bubble"></div>
        <div class="bubble"></div>
        <div class="bubble"></div>

    </div>


    <!-- LOGIN PAGE -->

    <div class="container" id="loginPage">

        <h2>Scient Student Login</h2>

        <marquee direction="left"
                 behavior="scroll"
                 scrollamount="5">
            Welcome to Scient
        </marquee>

        <form onsubmit="login(event)">

            <div class="form-group">

                <label>Username:</label>

                <input type="text"
                       id="username"
                       placeholder="Enter Username"
                       required>

            </div>

            <div class="form-group">

                <label>Password:</label>

                <input type="password"
                       id="password"
                       placeholder="Enter Password"
                       required>

            </div>

            <div class="buttons">

                <input type="submit" value="Login">

                <input type="reset" value="Clear">

            </div>

        </form>

        <div class="link">

            Don't have an account?

            <a onclick="showRegister()">
                Register Here
            </a>

        </div>

    </div>


    <!-- REGISTRATION PAGE -->

    <div class="container hidden" id="registrationPage">

        <h2>Scient Student Registration Form</h2>

        <marquee direction="left"
                 behavior="scroll"
                 scrollamount="5">
            Welcome to Scient
        </marquee>

        <form onsubmit="registerStudent(event)">

            <!-- First Name -->

            <div class="form-group">

                <label>First Name:</label>

                <input type="text"
                       name="firstName"
                       placeholder="Enter First Name"
                       required>

            </div>

            <!-- Last Name -->

            <div class="form-group">

                <label>Last Name:</label>

                <input type="text"
                       name="lastName"
                       placeholder="Enter Last Name"
                       required>

            </div>

            <!-- Gender -->

            <div class="form-group gender">

                <label>Gender:</label>

                <input type="radio"
                       name="gender"
                       value="Male"
                       required>

                <label>Male</label>

                <input type="radio"
                       name="gender"
                       value="Female">

                <label>Female</label>

                <input type="radio"
                       name="gender"
                       value="Other">

                <label>Other</label>

            </div>

            <!-- Date of Birth -->

            <div class="form-group">

                <label>Date of Birth:</label>

                <input type="date"
                       name="dob"
                       required>

            </div>

            <!-- Languages Known -->

            <div class="form-group">

                <label>Languages Known:</label>

                <select name="languages" required>

                    <option value="">
                        --Select Language--
                    </option>

                    <option value="English">English</option>

                    <option value="Hindi">Hindi</option>

                    <option value="Telugu">Telugu</option>

                    <option value="Tamil">Tamil</option>

                    <option value="Kannada">Kannada</option>

                </select>

            </div>

            <!-- Address -->

            <div class="form-group">

                <label>Address:</label>

                <textarea name="address"
                          rows="4"
                          placeholder="Enter Your Address"
                          required></textarea>

            </div>

            <!-- Buttons -->

            <div class="buttons">

                <input type="submit" value="Register">

                <input type="reset" value="Clear">

                <button type="button"
                        onclick="showLogin()">
                    Back to Login
                </button>

            </div>

        </form>

    </div>


    <!-- JAVASCRIPT -->

    <script>

        // Show Registration Page

        function showRegister() {

            document.getElementById("loginPage")
                .classList.add("hidden");

            document.getElementById("registrationPage")
                .classList.remove("hidden");

        }


        // Show Login Page

        function showLogin() {

            document.getElementById("registrationPage")
                .classList.add("hidden");

            document.getElementById("loginPage")
                .classList.remove("hidden");

        }


        // Login Validation

        function login(event) {

            event.preventDefault();

            var username =
                document.getElementById("username").value;

            var password =
                document.getElementById("password").value;

            if (username === "student" &&
                password === "12345") {

                alert("Login Successful!");

                showRegister();

            }

            else {

                alert("Invalid Username or Password!");

            }

        }


        // Student Registration

        function registerStudent(event) {

            event.preventDefault();

            alert("Student Registration Successful!");

            event.target.reset();

            showLogin();

        }

    </script>

</body>
</html>
