Résumé des requêtes PromQL

sum(rate(http_requests_total[1m])) : 
#Calcule le nombre moyen de requêtes HTTP reçues par seconde au total sur l'ensemble du serveur au cours de la dernière minute.

sum by (route) (rate(http_requests_total[1m])) : 
#Calcule le nombre moyen de requêtes HTTP par seconde sur la dernière minute en détaillant le trafic séparément pour chaque route (endpoint).

sum(rate(http_requests_total{status=~"5.."}[1m])) / sum(rate(http_requests_total[1m])) : 
#Calcule la proportion de requêtes HTTP ayant échoué avec une erreur serveur (codes 5xx) par rapport au trafic total sur la dernière minute.

histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[1m]))) : 
#Calcule le 95e percentile (p95) du temps de réponse des requêtes sur la dernière minute, c'est-à-dire la durée maximale sous laquelle 95 % des requêtes ont été traitées.

process_resident_memory_bytes{job="epf-app"} : 
#Affiche la quantité actuelle de mémoire RAM physique (RSS) utilisée par le processus de l'application surveillée sous le job epf-app.

up : 
#Indique l'état de disponibilité de chaque cible surveillée par Prometheus (1 si la collecte des métriques réussit et que le service est joignable, 0 s'il est inaccessible).


Requêtes personnalisées

sum(http_requests_total{route="/health"}) : 
#Calcule le nombre total brut de requêtes reçues uniquement sur la route /health depuis le démarrage du service (sans rate() car il ne s'agit pas d'un débit par seconde).

sum(rate(http_request_duration_seconds_sum[1m])) / sum(rate(http_request_duration_seconds_count[1m])) : 
#Calcule la latence moyenne des requêtes HTTP (en secondes) sur la dernière minute en divisant la somme des durées par le nombre total de requêtes.
