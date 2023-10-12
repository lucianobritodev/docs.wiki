Principais comandos da sintaxe do markdown para github e gitlab.


# Inserindo títulos:
- # Título 1
- ## Título 2
- ### Título 3
- #### Título 4
- ##### Título 6
- ###### Título 7

# Inserindo estilo de texto
Você pode indicar ênfase com texto em negrito, itálico, tachado, subscrito ou sobrescrito em campos de comentários e arquivos .md.

|           Estilo           |    Sintaxe     |   Atalho do teclado    |                 Exemplo                  |
|:--------------------------:|:--------------:|:----------------------:|:----------------------------------------:|
|          Negrito           |   * * ou _ _   | CTRL+B (Windows/Linux) |         \**This is bold text\**          |
|          Itálico           | ** ** ou __ __ | CTRL+I (Windows/Linux) |       \_This text is italicized\_        |
|          Tachado           |     ~~ ~~      |         Nenhum         |       \~~This was mistaken text\~~       |
| Negrito e itálico aninhado |  ** ** e _ _   |         Nenhum         | \**This text is _extremely_ important\** |
| Todo em negrito e itálico  |    *** ***     |         Nenhum         |    \***All this text is important\***    |
|         Subscrito          |  <sub> </sub>  |         Nenhum         |          \<sub>subscript\</sub>          |
|        Sobrescrito         |  <sup> </sup>  |         Nenhum         |         \<sup>superscript\</sup>         |

# Inserindo lista ordenada

1. James Madison
2. James Monroe
3. John Quincy Adams


# Inserindo lista não ordenada
- George Washington
* John Adams
+ Thomas Jefferson


# Inserindo lista de tarefas

- [x] #739
- [ ] https://github.com/octo-org/octo-repo/issues/740
- [ ] Add delight to the experience when all tasks are complete :tada:


# Inserindo comandos:
```
git status
git add
git commit
```


# Inserindo notas de rodapé
Here is a simple footnote[^1].

A footnote can also have multiple lines[^2].

[^1]: My reference.

[^2]: To add line breaks within a footnote, prefix new lines with 2 spaces.
This is a second line.


# Inserindo notificações
> [!NOTE]
> Highlights information that users should take into account, even when skimming.

> [!IMPORTANT]
> Crucial information necessary for users to succeed.
 
> [!WARNING]
> Critical content demanding immediate user attention due to potential risks.

ou

> **Note**
> This is a note

> **Important**
> Crucial information necessary for users to succeed.

> **Warning**
> This is a warning



# Inserindo imagem formatada
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://user-images.githubusercontent.com/25423296/163456776-7f95b81a-f1ed-45f7-b7ab-8fa810d529fa.png">
  <source media="(prefers-color-scheme: light)" srcset="https://user-images.githubusercontent.com/25423296/163456779-a8556205-d0a5-45e2-ac17-42d089e3c3f8.png">
  <img alt="Shows an illustrated sun in light mode and a moon with stars in dark mode." src="https://user-images.githubusercontent.com/25423296/163456779-a8556205-d0a5-45e2-ac17-42d089e3c3f8.png">
</picture>