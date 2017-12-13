1. Github'is Student Pack'i kaudu saab soetada tasuta domeeni Namecheap'ist ja pilveteenused arendajatele DigitalOcean'ist piiratud ajaks.
2. Kui DigitalOcean'is on hosting juba loodud, siis CMS'i (sisuhaldussüteemi) saab paigutada mitmel viisil. Esimene variant on ["ühekliikiga"](https://www.digitalocean.com/community/tutorials/how-to-use-the-wordpress-one-click-install-on-digitalocean) paigutus, teine variant on [LAMP](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-centos-7)'i installimine. Mina valisin "ühekliikiga" meetod.
3. Järgmisena, veebilehe turvalisuseks saab paigutada [SSL](https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-debian-8) sertifikaate. 
4. Kujundusmalli valik on tohutu suur. Mina valisin [Parallax One](https://onepagelove.com/parallax-one) kujundusmall.
5. Nüüd ma installisin otsingumootorit. Selleks ma valisin [Yoast SEO](https://yoast.com/wordpress/plugins/seo/). Optimiseerimiseks oli vaja korraks teha [sitemap](https://et.wordpress.org/plugins/google-sitemap-generator/) xml'i. Failis robot.txt on paigutatud kõik otsinguallikad (siit võib valida näiteks ainult Yahoo ja Google otsingut, et postitused/sisu saaks leida ainult nende kaudu), failis sitemap xml kasutaja määrab postitused, lehed vms millised saaks leida otsingu kaudu. 
6. A/B saidi testimiseks kasutasin[Google Analytics](https://www.google.com/analytics/) ja [heatmap](https://heatmap.me/). Siit saab uurida nt külalistest infot, aga heatmap'is isegi kuhu kasutaja vajutas. Mina veel kasutasin [MonsterInsights](https://wordpress.org/plugins/google-analytics-for-wordpress/) pluginat mis ühendab lehe Google Analytics'ga. Selleks, et ma saaks kohe näha Google Analytics admin paneelil(Dashboard), mina installisin pluginat Google Analytics Dashboard for WP ([GADWP](https://wordpress.org/plugins/google-analytics-dashboard-for-wp/))
7. [404page](https://wordpress.org/plugins/404page/) pluginaga saab teha eraldi "Not found" lehe.
8. Spämmi kommentaarides vältimiseks kasutasin [Akismet](https://wordpress.org/plugins/akismet/)Anti-Spam'i.
9. Lehe faviconi loomiseks kasutasin [All in one Favicon](https://wordpress.org/plugins/all-in-one-favicon/). Favicon'i genereerimiseks kasutasin [seda](https://wordpress.org/plugins/favicon-by-realfavicongenerator/)
10. Ma tegin uue lehe, mis kannab nimetusi "Contact". Siit ma tegin Form'id et kasutaja saaks mulle saata kiri, mis kohe tuleb mu mailile. Selleks ma kasutasin [Contact Form 7 ](https://wordpress.org/plugins/contact-form-7/). Samuti ma hoaian kliendilt kirjad andmebaasis [Contact Form CFDB7](https://wordpress.org/plugins/contact-form-cfdb7/)
11. Leidsin toredat plugin'it All-in-One WP Migration mis ekspordib WordPressi veebisaiti, sealhulgas andmebaasi, meediumifaili, jne. Eksportida saab mitmel moel, nt on olemas valikud nagu dropbox või onedrive.
12. Selleks, et luua enda oma Post Type, ma kasutasin pluginat [Custom Post Type UI](https://wordpress.org/plugins/custom-post-type-ui/)
13. Selleks et saaks postitused kommenteerida kasutasin [DISQUS](https://wordpress.org/plugins/disqus-comment-system/)süsteemi.
14. Kuna ma tegin e-poe selleks mina kasutasin Easy Digital Downloads ([EDD](https://wordpress.org/plugins/easy-digital-downloads/))
15. Sotsiaalvõrgustikuks ma valisin Twitter'it. [Easy Twitter Feed Widget](https://wordpress.org/plugins/easy-twitter-feed-widget/) - võimaldab kuvada Twitter'i postituste voog.
16. Selleks, et teised inimesed saaksid mind jälgida erinevates sotsiaalvõrgustikus, ma paigutasin oma veebilehel [Simple Follow Me Social Buttons Widget](https://wordpress.org/plugins/simple-follow-me-social-buttons-widget/)
17. Kiri saatmiseks administraatorile, paigutasin reCAPTCHA't mis pluginas Contact Form 7 juba oli pakkutud. Oli vaja ainult kätte saada võtmed siit ([link](https://www.google.com/recaptcha/intro/index.html)) ja pärast teha ühendus(integration)
18. Selleks et minu lehe saaks leida ka Bing otsingu kaudu, ma pidin registreerida oma veebilehe Bing otsingumootoris ja kinnitada seda installides [Verify Bing Webmaster Tools](https://wordpress.org/plugins/verify-bing-webmaster-tools/) pluginat.






