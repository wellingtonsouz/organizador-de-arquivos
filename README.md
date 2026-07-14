import os
import shutil

pasta = "." 
arquivos = os.listdir(pasta)

categorias = {'.txt': 'textos', 
              '.py': 'codigos',
              '.pdf': 'imagens',
              'png': 'imagens',
              'jpg': 'imagens',
              'jpeg':'imagens',
}

contador = 0

for arquivo in arquivos:
    caminho_completo = os.path.join(pasta, arquivo)

    if os.path.isdir(caminho_completo):
        continue

    if arquivo == 'teste.py':
        continue
    
    nome, extensao = os.path.splitext(arquivo)

    if extensao in categorias:
        categoria = categorias[extensao]

        if not os.path.exists(categoria):
            os.makedirs(categoria)

        origem = os.path.join(pasta, arquivo)
        destino = os.path.join(pasta, categoria, arquivo)
        shutil.move(origem, destino)

        contador += 1
        print(f'{arquivo} vai para a pasta: {categoria}')
    else:
           print(f'{arquivo} não tem categoria definida')

print(f'\n✅ Organização concluída! {contador} arquivo(s) movido(s).')
