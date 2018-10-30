### Limpar arquivo

echo "$(tail -1000 some.log)" > some.log

### Dez maiores arquivos 

du -hsx * | sort -rh | head -10

ou 

du -a /var | sort -n -r | head -n 10

### Zipar pasta

zip -r archive_name.zip folder_to_compress

### Conta pastas em diretório

ls -lR | grep ^d | wc -l

### Tamanho total do diretório

du -csh




---- filmes



counter = 0
(1..1000).each do |id|
  counter += 1 if Movie.where(id: id).blank?
end

Movie.where(id: (1..100000)).count

puts "Não achei o #{id}" if Movie.where(id: id).blank?


(Movie.where("id >= 2766749 AND id <= 4069370").count) == (Movie.all.count)

  4069370 - 2766749

