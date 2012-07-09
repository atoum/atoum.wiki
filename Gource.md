[`Gource`](http://code.google.com/p/gource/) est un logiciel permettant de retranscrire l'activité d'un dépôt de code au cours d'une temps sous la forme d'une vidéo.  
Utiliser en conjonction avec [`ffmpeg`](http://ffmpeg.org/), il permet d'obtenir ce genre ce genre de [résultat](http://www.youtube.com/watch?v=7X-p3TWalFY&feature=youtu.be). 
``` bash
#  gource -s 0.2 --stop-at-end -1024x768 --hide dirnames,filenames,usernames,mouse --max-file-lag 0.1 --date-format '%d/%m/%Y %T' --disable-auto-skip --max-files 10000 -output-ppm-stream - | nice -n19 ffmpeg -y -b:v 3000k -r 60 -f image2pipe -vcodec ppm -i - -vcodec libx264 -preset slower -crf 20 -bf 0 -threads 0 atoum.avi
```