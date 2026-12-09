# LabelChangerHelper

Este projeto tem o objetivo de facilitar a cópia de uma classificação porém marcando uma outra classe, pois no meu caso existiam classes que se referiam a proporção e tipo ao mesmo tempo. Nesse sentido, o presente projeto abre cada imagem e permite escolher qual das classes novas deve ter a marcação extra para os elementos.


## Minhas classes definidas (inicialmente):
<img width="809" height="379" alt="image" src="https://github.com/user-attachments/assets/a8383111-a81a-4f05-bde5-6bae0d8fd652" />

<img width="482" height="294" alt="image" src="https://github.com/user-attachments/assets/9b56b9f1-82a9-4e48-9168-ba0f68dda524" />

> Fonte: do autor. Imagem obtida pelo [LAPIG](https://lapig.iesa.ufg.br/)

> [!TIP]
> Por exemplo: Ou seja, poderia existir um arbusto pequeno ou grande que tenha folhas largas ou estreitas.


Neste projeto existem métodos responsáveis por:

- Criar uma cópia das classificações através da escolha ao abrir as imagens automaticamente.
- (Posteriormente após análises de resultados) Removedor de marcações diferentes de folhas largas de imagens com mais de uma marcação, pois a quantidade das outras classes acabavam sendo muito pequenas com relação ao restante.

> [!NOTE]
> No fim as classes restantes foram: folhas largas, capim capeta e folhas estreitas

<img width="398" height="457" alt="image" src="https://github.com/user-attachments/assets/37655abd-94aa-4402-a7b4-ae2a9e75878e" />
> Fonte: do autor.

# Bibliotecas necessárias 

- Python 3.8.0
> [!WARNING]
> **OBS:** Para conseguir fazer as manipulações com as imagens é necessário ter a base previamente baixada após realizar as classificações. [Como configurar e rodar o LabelStudio](https://labelstud.io/guide/quick_start)

# Como executar

Escolher qual método deseja executar e ajustar o método **main()** do arquivo **main.py** através do comando no terminal:
```
python main.py
```
