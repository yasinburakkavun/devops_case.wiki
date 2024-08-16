# KULLANILAN ARAÇLAR

* PYTHON
* FLASK
* DOCKER
* KUBERNETES 
* MİKUBE
* GİTHUB
* POSTMAN
* YAML
* jg
* BASH

Proje süreci boyunca yapay zeka dan ve çeşitli forum sitelerinden yardım aldım. İlk defa bir proje de kubernetes kullandığımdan dolayı proje de karşılaştığım hatanın çözüm yolunu anlamak da ve çözüm yollarını ararken zorluk yaşadım. Benim için çok keyifli ve öğretici bir proje oldu.


# API TEST EKRAN GÖRÜNTÜLERİ

Aşağıda Postman kullanarak API'nizin çeşitli isteklerinin ekran görüntüleri bulunmaktadır:

### GET
![](https://github.com/yasinburakkavun/case_bestofcloudforme/blob/master/Ekran%20G%C3%B6r%C3%BCnt%C3%BCs%C3%BC%20-%202024-08-14%2017-38-23.png)


### HEALTH
![](https://github.com/yasinburakkavun/case_bestofcloudforme/blob/master/Ekran%20G%C3%B6r%C3%BCnt%C3%BCs%C3%BC%20-%202024-08-14%2017-38-35.png)


### POST
![](https://github.com/yasinburakkavun/case_bestofcloudforme/blob/master/Ekran%20G%C3%B6r%C3%BCnt%C3%BCs%C3%BC%20-%202024-08-14%2017-38-14.png)


# HATALAR

### 
![](https://github.com/yasinburakkavun/case_bestofcloudforme/blob/master/Ekran%20G%C3%B6r%C3%BCnt%C3%BCs%C3%BC%20-%202024-08-16%2013-33-44.png)

Yukarıdaki hatayı pod durumunu kontrol ederken aldım. Podun neden çalışmadığını anlamak için loglarını baktım ama bir sonuç elde edemedim. Yeniden dağıtım yaptım. Dosya uzantılarının ve kodlarımın içerisinde hata olup olmadığının kontrolünü sağladım ama bir sonuç elde edemedim. En son olarak podları silip tekrar yeniden başlatmayı denedim fakat hatayı çözemedim.

### Docker build hatası:

![](https://github.com/yasinburakkavun/case_bestofcloudforme/blob/master/Ekran%20G%C3%B6r%C3%BCnt%C3%BCs%C3%BC%20-%202024-08-13%2013-20-45.png)

Çözüm:
requirements.txt dosyasını klasöre eklenmek.

### Docker bağlanma hatası:

![](https://github.com/yasinburakkavun/case_bestofcloudforme/blob/master/Ekran%20G%C3%B6r%C3%BCnt%C3%BCs%C3%BC%20-%202024-08-13%2013-10-09.png)

Çözüm:
```bash
sudo usermod -aG docker $USER

ls -l /var/run/docker.sock

sudo systemctl restart docker

sudo docker ps



