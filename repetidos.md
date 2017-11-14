[1] pry(main)> f = File.new("repetidos.csv", 'w')


=> #<File:repetidos.csv>


[2] pry(main)> f << Movie.select(:original_title,:year).group(:original_title,:year).having("count(*) > 1").size


=> #<File:repetidos.csv>


[3] pry(main)> f.close


=> nil


[4] pry(main)> exit