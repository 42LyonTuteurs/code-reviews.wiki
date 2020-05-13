### Code Review sur le projet Cub3D de Lolopez
---

## Implicite cast & Explicite Cast
Dans d'autre langage telle que le **c++**, oblige de faire un cast explicite sur les mallocs, par exemple ceci n'est pas conseillé :

```c
if (!(cub = malloc(sizeof(t_cub_data)))) return (ft_printf("Malloc() failed."));
```

Tandis que ceci est plus approprié :
```c
if (!(cub = (t_cub_data)malloc(sizeof(t_cub_data)))) return (ft_printf("Malloc() failed."));
```

> https://github.com/42LyonTuteurs/code-reviews/issues/2

## Organisation et nommage
Il est important pour la lisibilité de son code de nommer ses fonctions dans une seul langue (de préférence l'anglais) et de mettre des noms court et le plus clair possible. (ex: ft_strlen, ft_split,...).

S'organiser dans ses dossier est une étape importante afin de permettre à toute l'équipe de se retrouver.
Voici l'exemple d'une arborescence organisé :

```
./includes/

./assets/

./srcs/

./srcs/engine/

./srcs/utils/

./srcs/core/

./srcs/keys/

./main.c
```

> https://github.com/42LyonTuteurs/code-reviews/issues/3
> https://github.com/42LyonTuteurs/code-reviews/issues/4
> https://github.com/42LyonTuteurs/code-reviews/issues/12

## Découpage, simplification
Assembler plusieurs conditions sur une seul ligne, ne pas indenter son code ou mettre plusieurs lignes similaire est fréquent et c'est une mauvaise pratique.
En découpant sont code sur plusieurs fonctions ou en créant des fonctions pour des lignes qui se répète, nous allons pouvoir augmenter la clarté du code, sont optimisation et éventuellement sa vitesse d'exécution.
Indenter sont code permettra de mieux comprendre ce dernier.

> https://github.com/42LyonTuteurs/code-reviews/issues/8
> https://github.com/42LyonTuteurs/code-reviews/issues/11

## Garbage collector, free, null

Une fonction free + pointeur a NULL permet de simplifier le code et de s'assurer de ne pas faire un double free.
La fonction strdel fait ce taff :

```c
    void	ft_strdel(char **as)
    {
	if (as != NULL)
	{
		free(*as);
		*as = NULL;
	}
    }
```

En utilisant une liste chaînée de pointeur, vous avez la possibilité de créer un garbage collector qui permettra de s'assurer de supprimer toutes les allocations de mémoire avant de finir un programme.

Vous pouvez aussi déclarer une structure global afin d’accéder a sa structure de partout.
`exemple:`
```c
struct s_data
{
    int   x;
    int   y;
    char  *str;
};

struct s_data  data(void)
{
   static struct s_data data = (struct s_data){};

   return (&data);
}

int  main(void)
{
    data()->x = 89;
    data()->y = 1;
    data()->str = ft_strdup("pouet");
}
```
> https://github.com/42LyonTuteurs/code-reviews/issues/10

## Makefile, header

En utilisant le -I a la compilation pour indiquer le dossier des header, cela vous permettra de renseigner seulement le nom du fichier des header et non son chemin.
Ce qui permettra de passer de ceci :
```c
#include "../../includes/cub3d.h"
```
A ceci :
```c
#include "cub3d.h"
```
> https://github.com/42LyonTuteurs/code-reviews/issues/14
