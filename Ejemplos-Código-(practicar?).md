**entre el < y el ? no hay separación pero no se ve en la wiki si lo pongo junto**

< ?php

$a = 34;

$b = 21;

$ab = $a*(1+$b/100);

echo "El preu net és de $a €, i amb el $b % d'IVA, són $ab";

? >

-------------------------------------------------------

< ?php

    $nom_de_dia = array("Dilluns", "Dimarts", "Dimecres", "Dijous", "Divendres", "Dissabte", "Diumenge");

    $dia=7;

    $num_dia = $dia-1;

    $nd = $nom_de_dia[$num_dia];

    echo $nd;

?>

-------------------------------------------------------

<?php

$solucio_web = '"acacia": "acàcia","acci": "acci","accia": "àccia","accio": "acció","aci": "ací","auc": "aüc","auca": "auca","aviacio": "aviació","avocacio": "avocació","caca": "caca","cacau": "cacau","cacic": "cacic","cai": "cai","caiac": "caiac","cau": "cau","caua": "caua","caucio": "caució","cava": "cava","cavea": "càvea","cavec": "càvec","cavo": "cavó","cec": "cec","cia": "cia","civic": "cívic","civica": "cívica","coa": "coa","coaccio": "coacció","coc": "coc","coca": "coca","coccic": "còccic","coccica": "còccica","coccio": "cocció","coco": "coco o cocó","cocou": "cocou","coi": "coi","cova": "cova","cove": "cove","cua": "cua","cuc": "cuc","cuca": "cuca","cuic": "cuïc","eci": "eci","eco": "eco","ecoic": "ecoic","ecoica": "ecoica","ecu": "ecu","eoce": "eocè","evacuacio": "evacuació","eveccio": "evecció","eviccio": "evicció","evocacio": "evocació","iac": "iac","ica": "ica","icac": "icac","iuca": "iuca","oca": "oca","ocea": "oceà","oci": "oci","ovacio": "ovació","vaca": "vaca","vacacio": "vacació","vacci": "vaccí","vacu": "vacu","vacua": "vàcua","vici": "vici","vocacio": "vocació"';
foreach (explode(",", $solucio_web) as $v) {

    $temp = explode(":", $v);

    $solucio[] = $resultado = str_replace('"', '', trim($temp[1]));

}

//var_dump($solucio);


$comptador4 = 0;

$comptador5 = 0;

$comptador6 = 0;

$comptador7 = 0;

foreach ($solucio_web as $f) {

***

    echo "Valor actual $f (";
    echo strlen($f);
    echo ")<br>";
    if (strlen($f) == 4) {
        $comptador4 ++;
    } elseif (strlen($f) == 5) {
        $comptador5 ++;
    } elseif (strlen($f) == 6) {
        $comptador6 ++;
    } elseif (strlen($f) == 7) {
        $comptador7 ++;
    }
}
echo "Paraules amb 4 lletres = ";
echo $comptador4;
echo "<br>";

echo "Paraules amb 5 lletres = ";
echo $comptador5;
echo "<br>";

echo "Paraules amb 6 lletres = ";
echo $comptador6;
echo "<br>";

echo "Paraules amb 7 lletres = ";
echo $comptador7;
echo "<br>";
?>
***
