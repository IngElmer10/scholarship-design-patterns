# Diagramas de clases por caso de uso — Mermaid

Versiones Mermaid de los casos de uso, también disponibles en el [README principal](../README.md). Las [imágenes originales](../img/) se conservan como referencia. Los diseños editables originales están en [Diagramas.drawio](../Diagramas.drawio).

#### CU01 — Login / Logout
```mermaid
classDiagram
direction LR
class AuthController {
  +login()
  +doLogin()
  +logout()
  +dashboard()
}
class UsuarioModel {
  +__construct()
  +findByCodigo(codigo)
}
class Session {
  +start()
  +regenerate()
  +destroy()
}
class LoginView {
  +auth/login.view.php
}
class DashboardView {
  +auth/dashboard.view.php
}
AuthController --> UsuarioModel : doLogin()
AuthController --> Session : doLogin()/logout()
AuthController --> LoginView : render_view(login)
AuthController --> DashboardView : render_view(dashboard)
AuthController ..> LoginView : redirect_to(auth/login)
AuthController ..> DashboardView : redirect_to(dashboard)
```

#### CU02 — Gestionar convocatoria
```mermaid
classDiagram
direction LR
class ConvocatoriaController {
  +index()
  +create()
  +edit()
  +store()
  +update()
  +close()
}
class ConvocatoriaModel {
  +__construct()
  +all()
  +find(id)
  +existsDuplicate(nombre,gestion,tipo,excludeId)
  +create(data)
  +update(id,data)
  +close(id)
  +createWithRequisitos(conv,requisitos)
  +updateWithRequisitos(id,conv,requisitos)
}
class RequisitoModel {
  +__construct()
  +byConvocatoria(idConv)
  +replaceForConvocatoria(idConv,requisitos)
}
class ConvocatoriaIndexView {
  +convocatoria/index.view.php
}
class ConvocatoriaFormView {
  +convocatoria/form.view.php
}
ConvocatoriaController --> ConvocatoriaModel : CRUD convocatoria
ConvocatoriaController --> RequisitoModel : edit()/validaciones
ConvocatoriaModel --> RequisitoModel : createWithRequisitos()/updateWithRequisitos()
ConvocatoriaController --> ConvocatoriaIndexView : render_view(index)
ConvocatoriaController --> ConvocatoriaFormView : render_view(create/edit)
ConvocatoriaController ..> ConvocatoriaIndexView : redirect_to(convocatoria)
ConvocatoriaController ..> ConvocatoriaFormView : redirect_to(create/edit)
```

#### CU03 — Registrar postulación
```mermaid
classDiagram
direction LR
class PostulacionController {
  +convocatoriasDisponibles()
  +form()
  +store()
}
class ConvocatoriaModel {
  +abiertasEnPlazo()
  +find(id)
}
class PostulacionModel {
  +findForUserConv(idUsuario,idConv)
  +create(data)
}
class ConvocatoriasView {
  +postulacion/convocatorias.view.php
}
class PostulacionFormView {
  +postulacion/form.view.php
}
class DocumentoUploadView {
  +documento/upload.view.php
}
PostulacionController --> ConvocatoriaModel : lista/valida plazo
PostulacionController --> PostulacionModel : valida duplicado/crea
PostulacionController --> ConvocatoriasView : render_view(convocatoriasDisponibles)
PostulacionController --> PostulacionFormView : render_view(form)
PostulacionController ..> ConvocatoriasView : redirect_to(postulacion)
PostulacionController ..> PostulacionFormView : redirect_to(postulacion/form?id_conv)
PostulacionController ..> DocumentoUploadView : redirect_to(documento/upload?id_post)
```

#### CU04 — Cargar documentación
```mermaid
classDiagram
direction LR
class DocumentoController {
  +misPostulaciones()
  +upload()
  +doUpload()
}
class PostulacionModel {
  +find(id)
  +byUser(idUsuario)
  +setEstado(id,estado)
}
class RequisitoModel {
  +byConvocatoria(idConv)
}
class DocumentoModel {
  +estadoPorRequisito(idPost)
  +upsert(idPost,idReq,ruta,estado,obs)
}
class DocumentoMisPostulacionesView {
  +documento/mis_postulaciones.view.php
}
class DocumentoUploadView {
  +documento/upload.view.php
}
DocumentoController --> PostulacionModel : validar dueño/cambiar estado
DocumentoController --> RequisitoModel : requisitos por convocatoria
DocumentoController --> DocumentoModel : estado y carga
DocumentoController --> DocumentoMisPostulacionesView : render_view(misPostulaciones)
DocumentoController --> DocumentoUploadView : render_view(upload)
DocumentoController ..> DocumentoUploadView : redirect_to(documento/upload?id_post)
DocumentoController ..> DocumentoMisPostulacionesView : redirect_to(documento)
```

#### CU05 — Revisar documentación
```mermaid
classDiagram
direction LR
class RevisionController {
  +bandeja()
  +ver()
  +guardar()
}
class PostulacionModel {
  +pendientesRevision()
  +find(id)
  +setEstado(id,estado)
}
class DocumentoModel {
  +estadoPorRequisito(idPost)
  +setRevision(idPost,idReq,estado,obs)
}
class RequisitoModel {
  +byConvocatoria(idConv)
}
class RevisionBandejaView {
  +revision/bandeja.view.php
}
class RevisionVerView {
  +revision/ver.view.php
}
RevisionController --> PostulacionModel : bandeja/estado final CU05
RevisionController --> DocumentoModel : revisar cada documento
RevisionController --> RequisitoModel : contexto de revisión
RevisionController --> RevisionBandejaView : render_view(bandeja)
RevisionController --> RevisionVerView : render_view(ver)
RevisionController ..> RevisionBandejaView : redirect_to(revision)
```

#### CU06 — Evaluar postulante
```mermaid
classDiagram
direction LR
class EvaluacionController {
  +bandeja()
  +evaluar()
  +guardar()
}
class PostulacionModel {
  +aptasEvaluacion()
  +find(id)
  +setEstado(id,estado)
}
class EvaluacionModel {
  +findByPostulacion(idPost)
  +upsert(data)
}
class EvaluacionBandejaView {
  +evaluacion/bandeja.view.php
}
class EvaluacionFormView {
  +evaluacion/evaluar.view.php
}
EvaluacionController --> PostulacionModel : valida habilitación y estado
EvaluacionController --> EvaluacionModel : persistir evaluación
EvaluacionController --> EvaluacionBandejaView : render_view(bandeja)
EvaluacionController --> EvaluacionFormView : render_view(evaluar)
EvaluacionController ..> EvaluacionFormView : redirect_to(evaluacion/evaluar?id_post)
EvaluacionController ..> EvaluacionBandejaView : redirect_to(evaluacion)
```

#### CU07 — Consultar estado de postulación
```mermaid
classDiagram
direction LR
class EstadoController {
  +misPostulaciones()
  +ver()
}
class PostulacionModel {
  +byUser(idUsuario)
  +find(id)
}
class ConvocatoriaModel {
  +find(id)
}
class RequisitoModel {
  +byConvocatoria(idConv)
}
class DocumentoModel {
  +estadoPorRequisito(idPost)
}
class ResultadoModel {
  +publicadosPorUsuario(idUsuario)
}
class EstadoIndexView {
  +estado/index.view.php
}
class EstadoVerView {
  +estado/ver.view.php
}
EstadoController --> PostulacionModel
EstadoController --> ConvocatoriaModel
EstadoController --> RequisitoModel
EstadoController --> DocumentoModel
EstadoController --> ResultadoModel
EstadoController --> EstadoIndexView : render_view(misPostulaciones)
EstadoController --> EstadoVerView : render_view(ver)
EstadoController ..> EstadoIndexView : redirect_to(estado)
```

#### CU08 — Publicar resultados
```mermaid
classDiagram
direction LR
class ResultadoController {
  +index()
  +publicar()
}
class ConvocatoriaModel {
  +all()
  +find(id)
}
class PostulacionModel {
  +evaluadasPorConvocatoria(idConv)
  +countByConvocatoria(idConv)
  +setEstado(id,estado)
}
class ResultadoModel {
  +upsert(data)
}
class ResultadoIndexView {
  +resultado/index.view.php
}
ResultadoController --> ConvocatoriaModel : lista/valida convocatoria
ResultadoController --> PostulacionModel : ranking y completitud
ResultadoController --> ResultadoModel : publicación
ResultadoController --> ResultadoIndexView : render_view(index)
ResultadoController ..> ResultadoIndexView : redirect_to(resultado)
```
