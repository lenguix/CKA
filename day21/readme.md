## Generar llave privada para cliente
openssl genrsa -out admintest.key 2048

## Solicitar firma de certificado
openssl req -new -key admintest.key -out admintest.csr -subj "/CN=admintest"

## crear manifiesto de CertificateSigningRequest con el .csr codificado
- cat admintest.csr | base64 | tr -d "\n"
- agregar resultado codificado en spec.request del manifiesto
- k apply -f csr.yaml

## ver solicitudes de firmas
kubectl get csr

## aprobar solicitud
kubectl certificate approve <name>

## Ver  certificado de cliente para entrega (propiedad certificate)
k get csr <name> -o yaml

## decodificar el certificado
echo "<certificate>" | base64 -d

# Ya con el certificado el cliente puede agregarlo en su kubeconfig

# cabe recalcar que aun no tiene roles en el cluster, esto se le debe agregar mediante RBAC