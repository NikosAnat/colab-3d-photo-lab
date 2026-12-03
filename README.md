# LithoLab

Εργαλείο του **coLab Makerspace** (Πάτρα) για κηροπήγια lithophane: βάζεις φωτογραφίες, τις ρυθμίζεις και κατεβάζεις STL έτοιμο για 3D εκτύπωση. Τρέχει ολόκληρο στον browser. Οι φωτογραφίες δεν ανεβαίνουν πουθενά.

## Τι κάνει

- **Σχήματα:** κύκλος, κυματιστό, τετράγωνο, εξάγωνο, σε ίσιο, βαρελάκι ή κωνικό προφίλ
- **Φωτογραφίες:** 1–4 γύρω-γύρω, ή μία σε κάθε πλευρά στο τετράγωνο και στο εξάγωνο, με μετακίνηση και ζουμ
- **Επεξεργασία εικόνας:** φωτεινότητα, αντίθεση, μεσαίοι τόνοι, ευκρίνεια, αυτόματη ισορροπία τόνων
- **Κείμενο στη βάση:** π.χ. «Καλά Χριστούγεννα 2026»
- **Βάση για LED κερί:** πάτος, βάθρο που σηκώνει το κερί, δαχτυλίδι που το κεντράρει
- **Καπάκι:** προαιρετικό, με χείλος που μπαίνει στο άνοιγμα, τυπώνεται δίπλα στο ίδιο αρχείο
- **3D προεπισκόπηση** με αναμμένο ή σβηστό φως, και εξαγωγή binary STL

## Πώς δουλεύει

Η φωτεινότητα κάθε pixel γίνεται πάχος τοιχώματος: τα φωτεινά σημεία βγαίνουν λεπτά (~0,8 mm) και περνάει φως, τα σκούρα βγαίνουν χοντρά (~3 mm) και κόβουν το φως. Η εικόνα «τυλίγεται» γύρω από το σχήμα και το πάχος μετριέται κάθετα στην επιφάνεια.

## Εκτύπωση

Λευκό PLA, όρθιο, γέμισμα 100%, στρώση 0,12 mm, brim 5 mm. Μέσα μπαίνει μόνο LED κερί, ποτέ πραγματική φλόγα.

Η εφαρμογή είναι ένα αρχείο, `index.html`, μαζί με τις φωτογραφίες δείγματος. Η 3D προεπισκόπηση χρησιμοποιεί το [three.js](https://threejs.org) r128 από CDN.

## Φωτογραφίες δείγματος

Οι αρχικές φωτογραφίες στον φάκελο `samples/` είναι από το Wikimedia Commons, με άδεια **CC0** (ελεύθερες χρήσης, χωρίς υποχρέωση αναφοράς):

1. [Classic winter cabin (Unsplash)](https://commons.wikimedia.org/wiki/File:Classic_winter_cabin_(Unsplash).jpg)
2. [Reindeer-235247](https://commons.wikimedia.org/wiki/File:Reindeer-235247.jpg)
3. [A wood cabin in the snow (Unsplash)](https://commons.wikimedia.org/wiki/File:A_wood_cabin_in_the_snow_(Unsplash).jpg)
4. [Anderlecht Christmas Market (1)](https://commons.wikimedia.org/wiki/File:Anderlecht_Christmas_Market_(1).jpg)
5. [Christmas candle Greece](https://commons.wikimedia.org/wiki/File:Christmas_candle_Greece.jpg)
6. [Winter cabin in California (Unsplash LPS zk5MsqA)](https://commons.wikimedia.org/wiki/File:Winter_cabin_in_California_(Unsplash_LPS_zk5MsqA).jpg)
