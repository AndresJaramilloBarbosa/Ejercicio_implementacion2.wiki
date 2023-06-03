Welcome to the Ejercicio_implementacion2 wiki!

Link del modelo de clases realizado en GenMyModel:
https://app.genmymodel.com/api/projects/_cvDt8P9CEe2JlLbgf0QSMg/diagrams/_cvEVAv9CEe2JlLbgf0QSMg/svg

# Glosario de términos
- Plataforma - Canal: Entre estas dos clases existe una relación de tipo AGREGACION, dado que, tanto una Plataforma como un Canal pueden existir la una sin la otra, la multiplicidad entre estas es la siguiente, una Plataforma tiene muchos Canales, y un Canal tiene entre 1 o muchas Plataformas.

- Canal - Streamer: Entre estas dos clases existe una relación de tipo COMPOSICION ya que ambas clases no pueden existir la una sin la otra. La multiplicidad es la siguiente un Canal debe tener 1 Streamer, y un Streamer tiene entre 1 o muchos Canales.

- Streamer - Stream: Entre estas dos clases existe una relación de tipo COMPOSICION ya que ambas clases no pueden existirla una sin la otra. La multiplicidad es la siguiente Un Streamer tiene entre 1 a muchos Streams, y un Stream debe tener 1 Streamer.

- Stream - Categoria: Entre estas dos clases existe una relacion de tipo AGREGACION ya que un Stream existe sin la necesidad de tener una Categoria, además una Categoria puede existir sin la necesidad de tener un Stream. La multiplicidad es la siguiente un Stream tiene entre una a muchas Categorias, y una Categoria esta asociada a muchos Streams.

- App - Plataforma: Entre estas dos clases existe una relación de tipo AGREGACION ya que una Plataforma puede existir sin estar relacionada a una App. La multiplicidad es la siguiente una App tiene muchas Plataformas y una Plataforma solo esta asociado a una App.



