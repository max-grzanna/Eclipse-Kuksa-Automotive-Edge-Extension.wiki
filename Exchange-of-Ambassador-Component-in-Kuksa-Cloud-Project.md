# Exchange of Ambassador Component in Kuksa Cloud Project

## Required changes to exchange the Ambassador Component in the Kuksa Cloud Project: 
### Chart.yaml, line 47:
* name: Emissary Ingress
* version: ~7.2.0 
### Values.yaml: 
* line 97: emissary-ingress
### each mapping in templates/ambassador: 
* apiVersion usually located in line 11/12: getambassador.io/v3alpha1