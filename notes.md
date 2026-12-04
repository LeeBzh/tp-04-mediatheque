## MED-401 - Un rapport de tests lisible · 30 min
**Étape 3
Le test qui échoue parfois est dix_jours_de_retard_sur_un_livre_coutent_1_40()

Le résultat attendu est 1.40, 
Le test échoue parfois car il renvoie 0 quand c'est un enfant qui emprunte et
la catégorie de l'emprunteur est variable.

La CI est verte car le test est relancé jusqu'à deux fois dans la CI
```xml
<rerunFailingTestsCount>2</rerunFailingTestsCount>
```

## MED-402

lien vers le rapport : https://leebzh.github.io/tp-04-mediatheque/

ajout d'un job pour conserver l'historique du rapport précédent

## MED-403

débit (requetes par seconde)
```sql
sum(rate(mediatheque_http_requests_total{status=~"5.."}[1m])) / sum(rate(mediatheque_http_requests_total[1m])) or vector(0)
```
-> 9 requetes/s/utilisateur X 20 utilisateurs = 180 requêtes/s

taux d'erreurs (statut 5xx)
```sql
sum(rate(mediatheque_http_requests_total{status=~"5.."}[1m])) / sum(rate(mediatheque_http_requests_total[1m])) or vector(0)
```



P95 des temps de réponse
```sql
histogram_quantile(0.95, sum by (le) (rate(mediatheque_http_request_duration_seconds_bucket[1m])))
```

