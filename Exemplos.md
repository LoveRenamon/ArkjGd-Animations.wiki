# Playermodel
O playermodel consiste basicamente de algumas partes, mas aqui teremos um exemplo mais avançado.
```v
/* Variables */
// Nome do personagem e da pasta que ficará contida o mdl e materiais por default
$definevariable Name "test"

// nome dos attachments para os olhos, não recomendo trocar (segue o padrão do Left 4 Dead)
$definevariable reye "righteye"
$definevariable leye "lefteye"

// posição dos olhos X Y Z esquerdo, o direito é espelhado
$definevariable eyex "1.77897"
$definevariable eyey "-0.78613"
$definevariable eyez "68.5638"

// Prefixo do material dos olhos, e sua escala respectivamente
$definevariable eyetex "eyeball_"
$definevariable eyetexs "2.95"

// Respectivamente: raio do olho e ângulo da convergência/estrabismo
$definevariable eyer "1.5"
$definevariable eyed "3"

// Limite de movimento para esquerda, direita, cima e baixo
$definevariable eyedeflection "45"

// Massa em Kg do Ragdoll
$definevariable mass "45"

// Nomes simplificados da Valve (Mude somente se for usar outro padrão)
$include "../ArkjGd-Animations/includes/var_valvebones.qci"

// nome do nosso primeiro arquivo a ser lido pelo QC relativo à "mesh", relativo à "mesh" e omitindo o formato (SMD ou DMX)
$definevariable proportion "base"

// onde fica o .vta (se aplicável)
$definevariable vta "base.vta"

// Collision / Physics model/mesh
$definevariable physics "mesh/physics.dmx"

// Esqueleto de referência para a proportion_trick
$definevariable reference "anims/reference_male"

// Esqueleto do ragdoll, pode ser o mesmo de proportion
$definevariable ragdoll "anims/ragdoll"

// c_arms (viewmodel hands)
$definevariable c_arms "mesh/c_arms"

// onde o modelo será compilado
$modelname arkanjos/$Name$/pm.mdl

/* Base QCI */
// usa o algoritmo do zbrush para triangular toda malha que segue abaixo do comando
$zbrush

// Posição que aponta o "pra cima"
$upaxis "Z"

// pastas dos materiais em ordem hierarquica
$cdmaterials models/arkanjos/$Name$/skins
$cdmaterials models/arkanjos/$Name$
$cdmaterials "shared" ""

// propriedades físicas do objeto para hitbox, decalques e calculos defísica da engine
$surfaceprop "flesh"

// valores válidos são: "grate" "monster" "notsolid" "solid" "ladder"
// "grate" permite que balas varem o objeto
// "monster" marca como NPC
// "notsolid" permite que você atravesse
// "solid" é o valor padrão
// "ladder" marca como escada
$contents "solid"
//$jointcontents "<bone>" "<content_type_1>" "<content_type_2>" "<content_type_3>" ...
// é a versão que edita o osso/bone e todos os childens bone

// limite de movimento dos olhos
$maxeyedeflection $eyedeflection$

// para visão do NPC serverside
$eyeposition 0 0 $eyez$

// pivot para calcular o ponto de transição da iluminação
$illumposition 0 0 36

// ajusta a origen das malhas abaixo LX LY LZ RZ
$origin 0 0 0 0

// Escala
$scale 1.0

// opcional, útil para SMD, para DMX é preciso também configurar o crossfade em lagged values
$forcephonemecrossfade

// use $opaque em caso de não transparência
$mostlyopaque

// remova se o objeto ficar claro de mais
$ambientboost

// Collapsa qualquer bone que não estiver "weight painted"
$collapsebones

// Abrimos a pasta "mesh"
$pushd "mesh"

// Como abrimos o diretório "mesh" todo arquivo a partir daqui irá ser relativo à "./mesh" ao invés de "./"
// Não é necessária por extenção, pois o compilador da prioridade à DMX e depois SMD.

// $model é o parâmetro que permite uma série de implementações.
// use-o somente se necessário para poupar CPU
$model $Name$ $proportion$ {

// A estrutura dos olhos. Esses parâmetros ignoram o UVMap
// É importante primeiro ter o olho direito e depois o esquerdo, como nos Flexes. tudo é definido a cima em variáveis
	eyeball $eyer$ $head$ -$eyex$ $eyey$ $eyez$ $eyetex$r $eyer$ $eyed$ "unused" $eyetexs$
	eyeball $eyel$ $head$ $eyex$ $eyey$ $eyez$ $eyetex$l $eyer$ -$eyed$ "unused" $eyetexs$

// Para animar as palpebras automáticamente, é necessário que esteja nessa sequência:
//	eyelid "upper_right" $vta$ lowerer 1 -0.2813 neutral 0 0.1503 raiser 2 0.2446 split 0.1 eyeball "righteye"
//	eyelid "lower_right" $vta$ lowerer 3 -0.3553 neutral 0 -0.2877 raiser 4 -0.146 split 0.1 eyeball "righteye"
//	eyelid "upper_left" $vta$ lowerer 1 -0.2813 neutral 0 0.1503 raiser 2 0.2446 split -0.1 eyeball "lefteye"
//	eyelid "lower_left" $vta$ lowerer 3 -0.3553 neutral 0 -0.2877 raiser 4 -0.146 split -0.1 eyeball "lefteye"
// Manteremos os nomes iguais para que seja melhor compatível, mas flexes podem conter diferentes nomes se desejar.

// Aqui o novo método, usando DMX no lugar de SMD para os eyelids (palpebras) sendo:
// AU0 = meio | AU61 = esquerda | AU62 = direita | AU63 = cima | AU64 = baixo
//	DmxEyelid upper $proportion$ lowerer AU64 -0.3 neutral AU0 0.3 raiser AU63 0.7 righteyeball $reye$ lefteyeball $leye$
//	DmxEyelid lower $proportion$ lowerer AU64 -0.8 neutral AU0 -0.5 raiser AU63 -0.5 righteyeball $reye$ lefteyeball $leye$

// Isso só serve para ditar o vetor da iluminação da boca se usando o Material com o shader "Teeth"
	mouth 0 "mouth" $head$ 0 1 0

// Desabilita o Haedware Morphs (expressões faciais genrenciadas pelo hardware)
// Apesar de Hardware Morphs serem mais rápidas, Precisam ser configuradas pelo Blender e são exclusivas para
// o formato DMX
	noautodmxrules

// para adicionar expressões faciais avançadas, note que omitidos o "$" de "$include"
// navegue pelo repositório para mais detalhes
	include "includes/flex.qci"

// controladores para movimentar os olhos (você deve mante-los se for usar "eyeball")
	flexcontroller eyes range -$eyedeflection$ $eyedeflection$ eyes_updown
	flexcontroller eyes range -$eyedeflection$ $eyedeflection$ eyes_rightleft
}

// $body é a forma mais simples de adicionar malhas e partes do modelo.
$body "nome string" "file"

// para multiplas mesh dentro de um grupo/slider use $bodygroup.
// Limite de 256 partes (8bits limit) para viewmodel hands (c_arms)
// 4.294.967.296 (32bits limit) para worldmodel.
// Para calcular o limite multiplique todas as combinações, incluindo as em branco.

$bodygroup "Nome do Grupo1" {
	blank // para adicionar um "off" vazio
	studio "file1" // para adicionar cada nova mesh (dmx ou smd)
	studio "file2" // e assim por diante
}
// fechamos o diretório "mesh" e voltamos ao "root" do QC
$popd

// Sempre inclua proceduralbones para worldmodel (ao menos para os pulsos)
$proceduralbones "includes/proceduralbones.vrd"

// Attachments mínimos e obrigatórios, abra o arquivo para mais detalhes
$include "../ArkjGd-Animations/includes/attachment.qci"

// Attachments adicionais, usados por addons e outros jogos;
// Cada attachment "absolute" usa as coordenadas extraídas diretamente do Blender
$attachment head $head$ 0.68 -0.75 0 rotate -90 -90 0
$attachment lefteye $head$ $eyex$ $eyey$ $eyez$ absolute
$attachment righteye $head$ -$eyex$ $eyey$ $eyez$ absolute
$attachment nose $head$ 0 -3 59 absolute
$attachment mouth $head$ 0 -2.50656 64.9419 absolute
$attachment chest $chest$ 4 3 0 rotate 0 90 90
$attachment amulet $chest$ 4.3 1.8 0 rotate 0 90 90
$attachment hips $pelvis$ 0 1.8 0 rotate -90 -90 0
$attachment pouch1 $pelvis$ 5.5 1 2 rotate -90 -90 0
$attachment pouch2 $pelvis$ 6.5 0.5 -2 rotate -90 -90 0
$attachment righthand $handr$ 3 -0.5 0 rotate 0 0 0
$attachment lefthand $handl$ 3 -0.5 0 rotate 0 0 0
$attachment emp $handr$ 3 -0.5 0 rotate 0 0 0
$attachment emp_LH $handl$ 3 -0.5 0 rotate 0 0 0
//$attachment L_shoulderBladeAim $spine$ 2 -2 2.5 rotate 0 0 16
//$attachment R_shoulderBladeAim $spine$ 2 -2 -2.9 rotate 0 0 17

// Aumenta a iluminação para $ambientboost
// pelo que testei, funciona somente no Left 4 Dead e Left 4 Dead 2
$keyvalues {
	"AddedAmbientScale" "0.05"
}

// Lista de ossos que vamos remover e mover o weight paint para o "parent"
$alwayscollapse "blender_implicit"
$alwayscollapse "ValveBiped.forward"
$alwayscollapse "ValveBiped.Anim_Attachment_LH"
$alwayscollapse "ValveBiped.Anim_Attachment_RH"

// Força a hieraquia abaixo
$root $pelvis$
$heirarchy $pelvis$ ""
$heirarchy $spine$ $pelvis$
$heirarchy $stomach$ $spine$
$heirarchy $rib$ $stomach$
$heirarchy $chest$ $rib$
$heirarchy $neck$ $chest$
$heirarchy $head$ $neck$
$heirarchy $thighl$ $pelvis$
$heirarchy $calfl$ $thighl$
$heirarchy $footl$ $toel$
$heirarchy $thighr$ $pelvis$
$heirarchy $calfr$ $thighr$
$heirarchy $footr$ $toer$
$heirarchy $claviclel$ $chest$
$heirarchy $upperl$ $claviclel$
$heirarchy $forel$ $upperl$
$heirarchy $handl$ $forel$
$heirarchy $clavicler$ $chest$
$heirarchy $upperr$ $clavicler$
$heirarchy $forer$ $upperr$
$heirarchy $handr$ $forer$

// Força a existência desses ossos
$include "../ArkjGd-Animations/includes/bonemerge.qci"

/* Kinemáticas Invertidas */
//$ikchain "pelvis" "valvebiped.Bip01_Pelvis" Z 0 knee 0.707 0.707 0
$ikchain "rhand" $handr$ knee .7 .7 -.1
$ikchain "lhand" $handl$ knee .7 .7 -.1
$ikchain "rfoot" $footr$ knee .7 -.7 0 radius 21 center 0 0 0
$ikchain "lfoot" $footl$ knee .7 -.7 0 radius 21 center 0 0 0

// Isso indica um valor do quanto a kinemática deve ser aplicada antes de qualquer animação,
// o primeiro valor é a posição e o segundo a rotação
$ikautoplaylock "rhand" .5 .01
$ikautoplaylock "lhand" .5 .01
$ikautoplaylock "rfoot" .5 .01
$ikautoplaylock "lfoot" .5 .01

// A "$sequence" abaixo é obrigatória, e está no "base.qci" porque deve vir depois das "$ikchain",
// e para evitar bugs no render do Gmod, com a proportion_trick no final (se suitável)
$sequence "ragdoll" {
	mesh/$proportion$
	activity "ACT_DIERAGDOLL" 1
	fadein 0.2
	fadeout 0.2
	ikrule "rhand" release contact 0 fakeorigin 0 0 0 fakerotate 0 0 0 floor 0 height 0 radius 0 range 0 0 1 1 target 0
	ikrule "lhand" release contact 0 fakeorigin 0 0 0 fakerotate 0 0 0 floor 0 height 0 radius 0 range 0 0 1 1 target 1
	ikrule "rfoot" release contact 0 fakeorigin 0 0 0 fakerotate 0 0 0 floor 0 height 0 radius 0 range 0 0 1 1 target 2
	ikrule "lfoot" release contact 0 fakeorigin 0 0 0 fakerotate 0 0 0 floor 0 height 0 radius 0 range 0 0 1 1 target 3
}


/* Hitbox */
$cbox -20 20 0 20 20 75
$bbox -10 -15 0 10 15 75

$hboxset "default"
$hbox 0 $pelvis$ -7.26 -6.26 -6.50 7.26 -1.74 6.50 "pelvis"
$hbox 3 $stomach$ -3.20 -7.26 -6.76 4.80 6.74 6.76 "stomach"
$hbox 2 $rib$ -1.26 -7.77 -6.83 1.26 6.74 6.83 "ribs"
$hbox 2 $chest$ -0.40 -7.13 -6.25 6.40 5.13 6.25 "chest"
$hbox 1 $neck$ 3.76 -9.55 -3.83 9.27 -6.05 3.83 "neck"
$hbox 1 $head$ 1 -6.50 -6.69 15.51 6.50 6.81 "head"
$hbox 4 $upperr$ -1.24 -2.26 -1.96 6.27 2.26 2.56 "left arm"
$hbox 4 $forer$ -0.26 -2.50 -2.20 7.26 2.50 2.80 "left arm"
$hbox 4 $handl$ 0.01 -2.24 -3.16 5.01 2.76 3.36 "left hand"
$hbox 5 $upperr$ -1.24 -2.26 -2.56 6.27 2.26 1.96 "right arm"
$hbox 5 $forer$ -0.26 -2.50 -2.80 7.26 2.50 2.20 "right arm"
$hbox 5 $handr$ -0.49 -2.24 -3.26 5.51 2.76 3.26 "right hand"
$hbox 6 $thighl$ -1 -2.90 -2.75 5 3.10 2.75 "left leg"
$hbox 6 $calfl$ -0.76 -3 -2.50 4.76 3 2.50 "left leg"
$hbox 6 $footl$ -2 -2.50 -3.50 4 2.50 3.50 "left foot"
$hbox 6 $toel$ -1 -1.50 -4.50 5 1.50 4.50 "left foot"
$hbox 7 $thighr$ -1 -2.90 -2.75 5 3.10 2.75 "right leg"
$hbox 7 $calfr$ -0.76 -3 -2.50 4.76 3 2.50 "right leg"
$hbox 7 $footr$ -3 -1.50 -3.50 3 3.50 3.50 "right foot"
$hbox 7 $toer$ -1 -1.50 -4.50 5 1.50 4.50 "right foot"
$skipboneinbbox

/* Jigglebones */
include "includes/jigglebones.qci"

/* Ragdoll / Collision model */
$include "includes/physics.qci" // configurações do ragdoll

// Se necessário usar a proportion trick de CaptainBigButt
$include "includes/proportion_trick.qci"

$lockbonelengths // limita comprimento dos bones (?)
$lockdefinebones // limita existência dos bones (?)

$animblocksize 32 // (?)

// Indica que esses bones podem ter suas localização e rotação salvas
// para poupar espaço a custo de algo (será RAM, CPU ou GPU?)
$BoneSaveFrame $spine$ rotation
$BoneSaveFrame $stomach$ rotation
$BoneSaveFrame $rib$ rotation
$BoneSaveFrame $chest$ rotation
$BoneSaveFrame $thighl$ rotation
$BoneSaveFrame $calfl$ rotation
$BoneSaveFrame $footl$ rotation
$BoneSaveFrame $thighr$ rotation
$BoneSaveFrame $calfr$ rotation
$BoneSaveFrame $foorr$ rotation
$BoneSaveFrame $claviclel$ rotation
$BoneSaveFrame $upperl$ rotation
$BoneSaveFrame $forel$ rotation
$BoneSaveFrame $handl$ rotation
$BoneSaveFrame $clavicler$ rotation
$BoneSaveFrame $upperr$ rotation
$BoneSaveFrame $forer$ rotation
$BoneSaveFrame $handr$ rotation

// no final de tudo, usar as animações masculinas restantes 
$includemodel "m_anm.mdl"
//$includemodel "f_anm.mdl" // Para as animações feminínas
```
