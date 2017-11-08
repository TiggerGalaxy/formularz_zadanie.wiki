<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Zapis uczestnika na szkolenie</title>
</head>
<body>
    <form action="https://formspree.io/chopin104@gmail.com" method="post">
        <label for="imie">Imię:</label><br>
        <input type="text" id="imie" name="imie"><br>
        
        <label for="nazwisko">Nazwisko:</label><br>
        <input type="text" id="nazwisko" name="nazwisko"><br>
        
        <label for="email">Email:</label><br>
        <input type="email" id="email" name="email"><br>
        
        <label for="tel">Telefon:</label><br>
        <input type="number" id="tel" name="tel"><br>
        
        <label for="miasto">Miasto:</label><br> 
        <select>
            <option value="warszawa" name="miasto" id="miasto">Warszawa</option> 
            <option value="krakow" selected name="miasto" id="miasto">Kraków</option>
            <option value="gdansk" name="miasto" id="miasto">Gdańsk</option>
        </select><br>
        
        <label for="plec">Płeć:</label><br>
        <span>Mężczyzna:</span>
        <input type="radio" id="mezczyzna" name="plec">
        <span>Kobieta:</span>
        <input type="radio" id="kobieta" name="plec"><br>
        
        <label for="dane">Wyrażam zgode na przetwarzanie danych osobowych:</label><br>
        <input type="checkbox" id="dane" name="dane"><br>
        
        <label for="wiadomosc">Wiadomość:</label><br>
        <textarea name="wiadomosc" id="wiadomosc"
         cols="30" rows="10"></textarea><br>
        
        <input type="submit" value="Prześlji">
    </form>
</body>
</html>
