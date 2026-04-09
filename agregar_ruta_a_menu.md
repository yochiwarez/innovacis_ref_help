

agregar item a submenu de http://localhost:57920/Finanzas/Finanzas/


ir a http://localhost:57920/GestionTiempo/GestionTiempo/Seg_Acceso
agregar un acceso con los siguientes datos:
Orden: 1

Codigo: F015

Nombre Acceso: Finanzas_FlujoCajaConcepto

Descripcion Acceso: Flujo de caja concepto

Nivel: 1

IdPadre: Configuración Finanzas

Modulo: FINANZAS

Icono: tag

UrlAcceso: /Finanzas/Finanzas/Finanzas_FlujoCajaConcepto





luego agregar un rol acceso en 
http://localhost:57920/GestionTiempo/GestionTiempo/Seg_RolAcceso


Empresa: FAZYLNET
Rol: FINANZAS - ADMINISTRADOR // esto es los mas importante 
Principal: Finanzas_FlujoCajaConcepto // esto es como se mostrara en el menu; 

Secundario: F015
Codigo: vacío
Valor: vacío
Guardar

ES IMPORTANTE REINIAR EL PROGRAMA COMPLETO
