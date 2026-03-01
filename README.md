<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Service Remboursement</title>
<style>
body{
    font-family: Arial, sans-serif;
    background:#f3f5f4;
    margin:0;
}
.container{
    max-width:400px;
    margin:50px auto;
    background:#fff;
    padding:25px;
    border-radius:15px;
    box-shadow:0 5px 20px rgba(0,0,0,0.1);
}
h1{
    color:#1f5f46;
    text-align:center;
}
label{
    font-weight:bold;
    display:block;
    margin-top:15px;
}
input, select{
    width:100%;
    padding:12px;
    margin-top:5px;
    border-radius:10px;
    border:1px solid #ccc;
}
button{
    width:100%;
    padding:14px;
    margin-top:20px;
    border:none;
    border-radius:10px;
    background:#1f5f46;
    color:white;
    font-size:16px;
    cursor:pointer;
}
button:hover{
    background:#184c39;
}
.secure{
    text-align:right;
    color:green;
    font-weight:bold;
}
</style>
</head>

<body>
<div class="container">
<div class="secure">🔒 Sécurisé</div>
<h1>Formulaire de Remboursement</h1>

<form>
<label>Numéro de téléphone *</label>
<input type="tel" placeholder="06......" required>

<label>Opérateur</label>
<select>
<option>Choisir</option>
<option>Orange</option>
<option>SFR</option>
<option>FREE MOBILE</option>
<option>BOUYGUES</option>
</select>

<label>Banque</label>
<select>
<option>Choisir</option>
<option>Société générale </option>
<option>LCL</option>
<option>BNP Paribas</
option>
<option>Crédit agricole </
</select>

<label>Nom du titulaire *</label>
<input type="text" required>

<button type="submit">Valider</button>
</form>

</div>

</body>
</html>
