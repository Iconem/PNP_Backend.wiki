# Introduction

Le problème ["Perspective-n-Points"](https://en.wikipedia.org/wiki/Perspective-n-Point) (PnP) consiste, à partir d'une photo, à estimer les caractéristiques et la position de l'appareil de prise de vue. 

Cette estimation se fait à partir de *`n` points* dont on connaît à la fois les coordonnées réelles (en 3 dimensions) et les coordonnées dans la photo (en 2 dimensions). L'estimation repose sur une modélisation du comportement des appareils photo appelée "pinhole-camera" (on emploiera plutôt le terme "caméra" dans ce document). Cette modélisation repose sur la *projection en perspective*, d'où le nom du problème.

Dans ce document, on commence par présenter le modèle "pinhole-camera". Puis on présentera le problème PnP, basé sur cette modélisation.

# Modèle pinhole-camera

Dans ce modèle, on identifie l'ouverture de la caméra à un point unique ("pinhole") et on étudie comment se forme l'image dans le plan focal de la caméra grâce aux lois de l'optique géométrique. Il est à noter que l'image est "inversée" par rapport à l'objet réel.

<p align="center"><img src="https://github.com/Iconem/PNP_Backend/blob/main/docs/images/pinhole_camera.png" width="400"/></p>
<p align="center"><i>Schéma d'une caméra "pinhole"</i></p>

Dans la suite, ce qui nous intéresse est la manière de passer des coordonnées 3D aux coordonnées 2D, à partir des caractéristiques de l'appareil. Ces équations sont à la base de la résolution du problème PnP.

## Notations

Dans ce qui suit, on utilise les notations suivantes:
- $R \in M_{3,3}$ représente la rotation de la caméra dans le repère-monde.
- $t \in \mathbb{R}_3$ représente la position de la caméra dans le repère monde.
- $f$ représente la distance focale de la caméra.
- $h$ et $w$ représentent les dimensions de la photo en pixels ( $h$ : hauteur ; $w$ : largeur ).
- $P^{3D}_w=\begin{pmatrix}x^{3D}_w \\\\ y^{3D}_w \\\\ z^{3D}_w\end{pmatrix}$ désigne un point de l'espace, dans le repère monde (w=world)
- $P^{3D}_c=\begin{pmatrix}x^{3D}_c \\\\  y^{3D}_c\\\\ z^{3D}_c\end{pmatrix}$ désigne le même point, dans le repère de la caméra.
- $P^{proj}_c = \begin{pmatrix} x^{proj}_c\\\\ y^{proj}_c\\\\ z^{proj}_c\end{pmatrix}$ désigne la projection de $P^{3D}$ dans le plan de la caméra.
- $P^{2D} = \begin{pmatrix}x^{2D} \\\\ y^{2D}\end{pmatrix}$ désigne les coordonnées du points correspondant sur l'image, en pixels.


<p align="center"><img src="https://github.com/Iconem/PNP_Backend/blob/main/docs/images/projection_perspective.jpg" height="600"/></p>
<p align="center"><i>Projection d'un point dans le plan image de la caméra</i></p>


On pose également que l'image correspond au domaine $y_c \in [-\frac{1}{2}, \frac{1}{2}], x_c \in [-\frac{1}{2}, \frac{1}{2}]$ du plan de la caméra, $z_c = -f$, comme sur le schéma ci-dessous :

<p align="center"><img src="https://github.com/Iconem/PNP_Backend/blob/main/docs/images/plan_image_normalise.jpg" height="300"/></p>
<p align="center"><i>Plan image normalisé</i></p>


## Passage 3D -> 2D : projection perspective

Dans cette section, on suppose qu'il n'y a pas de distorsion. On cherche à exprimer les coordonnées $P^{2D}$ d'un point sur l'image en fonction de ses coordonnées dans l'espace, $P^{3D}_w$. 

On commence par exprimer les coordonnées du point dans le repère de la caméra, $P^{3D}_c$, en fonction de $P^{3D}_w$. 

$$P^{3D}_{c}=R^{-1} \times (P^{3D}_w - t)$$

Maintenant que l'on connaît les coordonnées du point 3D dans le repère caméra, on exprime le projeté $P^{proj}_c$ en fonction de $P^{3D}_c$. 

Par définition du plan image de la caméra :
$$z^{proj}_c = -f$$ 

Pour $x^{proj}_c$ et $y^{proj}_c$, on applique le théorème de Thalès :

$$\begin{matrix}x^{proj}_c = -f\frac{x^{3D}_c}{z^{3D}_c} \\\\ y^{proj}_c = -f\frac{y^{3D}_c}{z^{3D}_c} \end{matrix}$$

<p align="center"><img src="https://github.com/Iconem/PNP_Backend/blob/main/docs/images/projection_perspective_coupe.jpg" height="400"/></p>
<p align="center"><i>Projection d'un point dans le plan image - vue en coupe</i></p>


On normalise les coordonnées de $P^{proj}$ dans le plan image $y_c \in [-\frac{1}{2}, \frac{1}{2}], x_c \in [-\frac{1}{2}, \frac{1}{2}]$; ce qui nous donne :

$$P^{proj}_c = \begin{pmatrix} -f \times \frac{x^{3D}_c}{z^{3D}_c} \\\\ -\frac{fw}{h} \times \frac{y^{3D}_c}{z^{3D}_c}\end{pmatrix}$$

Pour finir, on en déduit les coordonnées-image, $P^{2D}$ :

$$
P^{2D} = \begin{pmatrix} -x^{proj}_c \times w \\\\ -y^{proj}_c \times h \end{pmatrix} = \begin{pmatrix} f \times w \times \frac{x^{3D}_c}{z^{3D}_c} \\\\ \frac{fw}{h} \times h \times \frac{y^{3D}_c}{z^{3D}_c} \end{pmatrix}
$$



(le $-$ provient du fait que l'image est inversée par rapport au projeté).

## Prise en compte de la distorsion

Nous avons adopté un modèle simplifié dans lequel la distorsion est dûe uniquement à un décalage du centre optique de la caméra. Autrement dit, le centre optique de la caméra a pour coordonnées $(c_x, c_y) \neq (0,0)$, ce qui a pour conséquence de décaler les points de la photo :
$$P^{proj}_c = \begin{pmatrix}-f \times \frac{x^{3D}_c}{z^{3D}_c} - c_x \\\\ -\frac{fw}{h} \times \frac{y^{3D}_c}{z^{3D}_c} -c_y \end{pmatrix}$$
puis :
$$P^{2D} = \begin{pmatrix} fw \times \frac{x^{3D}_c}{z^{3D}_c} + c_xw \\\\ \frac{fw}{h} \times h \times \frac{y^{3D}_c}{z^{3D}_c} + c_yh \end{pmatrix}$$

## Généralisation : Equation de projection 
En généralisant le raisonnement précédent, on peut résumer le lien entre un point $P^{3D}_w$ de l'espace et le point projeté $P^{proj}_c$ :

$$P^{proj}_c =  K \times [I_3 | 0] \times [R | t] \times P^{3D}_w$$

où $K = \begin{pmatrix}f & 0 & c_x \\\\ 0 & \frac{fw}{h} & c_y \\\\ 0 & 0 & 1\end{pmatrix}$ est appelée *matrice intrinsèque* de la caméra.


# Problème PnP
Le problème PnP consiste à estimer les paramètres intrinsèques (matrice $K$) et extrinsèques (position $t$ et rotation $R$) de la caméra, à partir de correspondances ($P^{3D}_w$ - $P^{proj}_c$).

## Nombre de points nécessaires
Dans notre cas, on cherche à déterminer **9 paramètres**  : 
- la focale $f$ => 1 paramètre
- le décentrage $(c_x, c_y)$ => 2 paramètres
- l'orientation de la caméra dans l'espace => 3 paramètres
- la position de la caméra dans l'espace => 3 paramètres
(les dimensions $w$ et $h$ de la photo sont connues)

Nous avons donc un problème à 9 degrés de liberté. La donnée d'une correspondance diminue les degrés de liberté du problème de 2. **Il faut donc au minimum 5 points pour obtenir une estimation** (problème P5P).
___
*Remarque 1 :* Dans la littérature, on peut trouver le problème P3P. Il s'agit du même problème mais dans le cas où les paramètres intrinsèques ( $f$, $c_x$, $c_y$ ) sont connus. Dans ce cas, on n'a plus que 6 degrés de liberté, donc 3 points suffisent.
___
*Remarque 2* : Dans la littérature, on parle le plus souvent de 11 paramètres, et donc de 6 points minimum. En effet, dans le cas général, la matrice intrinsèque de la caméra est de la forme :

 $K = \begin{pmatrix}f_x & s & c_x \\\\ 0 & f_y & c_y \\\\ 0 & 0 & 1\end{pmatrix}$ au lieu de  $K = \begin{pmatrix}f & 0 & c_x \\\\ 0 & \frac{fw}{h} & c_y \\\\ 0 & 0 & 1 \end{pmatrix}$ dans notre cas.
En effet, nous avons choisi de négliger les déformations des axes car elles sont difficiles à simuler. Ces déformations sont modélisées par le paramètre $s$ ("skew", ou "inclinaison") et par les deux "focales" $f_x$ et $f_y$ (tout se passe comme si l'axe $x$ était vu par un appareil de focale $f_x$ tandis que l'axe $y$ était vu par un appareil de focale $f_y$. Il s'agit d'une vue de l'esprit destinée essentiellement à gérer les photos rectangulaires, un appareil n'ayant bien sûr qu'une seule distance focale).
___
*Remarque 3* : Pour des raisons de facilité d'implémentation, notre solveur retourne le paramètre $vFOV$ au lieu de la longueur focale $f$. Il s'agit de l'angle d'ouverture vertical de la caméra, qui se déduit de la focale par la relation suivante :

$$tan(\frac{vFOV}{2}) = \frac{h}{2  f} \Leftrightarrow    vFOV = 2arctan(\frac{h}{2f})$$

<p align="center"><img src="https://github.com/Iconem/PNP_Backend/blob/main/docs/images/vFOV.jpg" height="300"/></p>
<p align="center"><i>Ouverture vertical, vFOV</i></p>


## Estimation de l'erreur

La résolution nous donne une estimation des matrices $K$ (paramètres intrinsèques), $R$ (orientation de la caméra dans l'espace) et $t$ (position de la caméra dans l'espace). On note $K^{\*}$, $R^{\*}$ et $t^{\*}$ ces estimations.

Pour estimer l'erreur, on re-projette les points 3D initiaux dans le plan de la caméra :
$$P^{proj*}_c = K^* \times [I_3 | 0] \times [R^{\*}| t^{\*}] \times P^{3D}_w$$
 On obtient ainsi des points correspondant sur la photo  :
$$P^{2D*} = \begin{pmatrix} P^{proj*}_c.x \times w \\\\ P^{proj*}.y \times h \end{pmatrix}$$

Puis, on compare avec les points 2D initiaux. On calcule ainsi une erreur par point  :
$$e_i = \frac{1}{2} \times \left( \frac{| x^{2D*} - x^{2D} |}{w} + \frac{| y^{2D*} - y^{2D} |}{h} \right)$$

 Enfin, on donne une estimation de l'erreur globale :
 $$E = \frac{1}{n}\sum_{i=1}^n e_i$$


