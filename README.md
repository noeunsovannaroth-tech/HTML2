<!DOCTYPE html>
<html>
<head>
    <title>Student Registration Form</title>
    <style>
        body{
            font-family: Arial, sans-serif;
              background-color: #5b95ec;
            color: #333;
        }

        h2{
            text-align: center;
        }

        table{
            width: 650px;
            margin: auto;
            border-collapse: collapse;
        }

        td{
            border: 1px solid rgb(236, 11, 157);
            padding: 12px;
        }

        .label{
            width: 150px;
            text-align: right;
            font-weight: bold;
        }

        input, textarea, select{
            padding: 5px;
        }

        .btn{
            text-align: center;
        }
    </style>
</head>
<body>

<h2>Student Registration Form</h2>

<form>
<table>
    <tr>
        <td class="label"><label for="student_id">Student ID</label></td>
        <td><input type="text" id="student_id" name="student_id" placeholder="e.g., STU12345" required></td>
    </tr>

    <tr>
        <td class="label"><label for="first_name">First Name</label></td>
        <td><input type="text" id="first_name" name="first_name" required></td>
    </tr>

    <tr>
     <td class="label"><label for="last_name">Last Name</label></td>
     <td><input type="text" id="last_name" name="last_name" required></td>
    </tr>

    <tr>
        <td class="label">Gender</td>
        <td>
            <input type="radio" name="gender"> Male
            <input type="radio" name="gender"> Female
        </td>
    </tr>

    <tr>
        <td class="label">Date of Birth</td>
        <td><input type="date"></td>
    </tr>

    <tr>
        <td class="label">Email</td>
        <td><input type="email"></td>
    </tr>

    <tr>
        <td class="label">Phone</td>
        <td><input type="text"></td>
    </tr>

    <tr>
        <td class="label"><label for="address">Address</label></td>
        <td><textarea id="address" name="address" rows="4"></textarea></td>
    </tr>

    <tr>
       <td class="label"><label for="course">Course</label></td>
        <td>
            <select id="course" name="course" required>
                <option value="">Select Course</option>
                <option value="cs">Computer Science</option>
                <option value="bus">Business</option>
                <option value="eng">English</option>
            </select>
        </td>
    </tr>

    <tr>
        <td class="label">Photo</td>
        <td><input type="file"></td>
    </tr>

    <tr>
        <td colspan="2" class="btn">
            <input type="submit" value="Save">
            <input type="reset" value="Clear">
        </td>
    </tr>
</table>
</form>

</body>
</html>
