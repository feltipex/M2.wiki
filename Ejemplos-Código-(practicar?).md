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
