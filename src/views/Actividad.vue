<template lang="pug">
  .curso-main-container.pb-3
    BannerInterno(icono="far fa-question-circle" titulo="Actividad didáctica")
    .container.tarjeta.tarjeta--blanca.p-4.p-md-5
      // Para cuestionario usar: ActividadController(:cuestionario="cuestionario") 
      // Para parrafo usar: ActividadController(:parrafo="parrafo")
      ActividadController(:cuestionario="cuestionario")
  </template>

<script>
import ActividadController from '@ecored-sena/base-kit/plugin/components/actividad/ActividadController.vue'

export default {
  name: 'ActividadDidactica',
  components: {
    ActividadController,
  },
  data: () => ({
    parrafo: {
      tema: 'Comprendiendo el diseño de presupuestos y estrategias de ahorro',
      titulo: 'Completar frases',
      introduccion:
        '<b> Objetivo:</b> identificar conceptos clave relacionados con el presupuesto personal, la cultura del ahorro y la planificación financiera.',
      instruccion:
        'Complete correctamente los enunciados con la palabra que falta según los contenidos estudiados en el componente formativo.',
      imagen: require('@/assets/actividad/imagen5.png'),
      barajarPreguntas: true,
      textos: [
        {
          id: 1,
          texto:
            'El [respuesta] personal es una herramienta que permite proyectar ingresos y egresos para mantener la estabilidad económica.',
          respuesta: 'presupuesto',
        },
        {
          id: 2,
          texto:
            'La constancia en el cumplimiento del presupuesto refleja un alto nivel de [respuesta] financiera.',
          respuesta: 'disciplina',
        },
        {
          id: 3,
          texto:
            'Ahorrar no es lo que sobra, sino lo que se [respuesta] guardar antes de gastar.',
          respuesta: 'planifica',
        },
        {
          id: 4,
          texto:
            'Un gasto innecesario que puede eliminarse sin afectar la calidad de vida básica se denomina gasto [respuesta].',
          respuesta: 'discrecional',
        },
        {
          id: 5,
          texto:
            'La cultura del ahorro promueve el uso responsable de los [respuesta] disponibles.',
          respuesta: 'recursos',
        },
        {
          id: 6,
          texto:
            'El estado de [respuesta] personales permite analizar la relación entre ingresos y egresos en un periodo determinado.',
          respuesta: 'resultados',
        },
        {
          id: 7,
          texto:
            'Cuando los ingresos son mayores que los egresos se generan una [respuesta] que puede destinarse al ahorro.',
          respuesta: 'utilidad',
        },
        {
          id: 8,
          texto:
            'Uno de los beneficios de ejecutar un presupuesto es la reducción del [respuesta] financiero.',
          respuesta: 'estrés',
        },
        {
          id: 9,
          texto:
            'Evitar gastos impulsivos y mantener límites presupuestales refleja [respuesta] financiera.',
          respuesta: 'disciplina',
        },
        {
          id: 10,
          texto:
            'Contar con un fondo de [respuesta] permite enfrentar gastos inesperados sin afectar el presupuesto.',
          respuesta: 'emergencia',
        },
      ],
    },
    cuestionario: {
      tema: 'Plan de marketing digital',
      titulo: 'Cuestionario',
      introduccion:
        '<b> Objetivo:</b> verificar la comprensión de los fundamentos del marketing, la analítica digital y las estrategias para formular un plan de mercadeo digital según el segmento de mercado.',
      barajarPreguntas: true,
      titulo_aprobado: '¡BUEN TRABAJO!',
      titulo_reprobado: 'VUELVA A INTENTARLO',
      preguntas: [
        {
          id: 1,
          texto:
            '¿Qué diferencia principalmente al marketing digital del marketing convencional?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'La necesidad de identificar al consumidor.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Los medios utilizados para desarrollar las estrategias.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'La formulación de objetivos comerciales.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'La búsqueda de satisfacción del cliente.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha respondido correctamente. Continúe fortaleciendo sus conocimientos sobre marketing digital.',
          mensaje_incorrecto:
            'Revise los conceptos y las estrategias del componente para fortalecer su comprensión.',
        },
        {
          id: 2,
          texto:
            'Una empresa habilita entregas a domicilio para ampliar su cobertura. ¿Qué variable del marketing mix modifica?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Precio.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Producto.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Promoción.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Plaza.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Ha respondido correctamente. Continúe fortaleciendo sus conocimientos sobre marketing digital.',
          mensaje_incorrecto:
            'Revise los conceptos y las estrategias del componente para fortalecer su comprensión.',
        },
        {
          id: 3,
          texto:
            'Antes de lanzar un producto, una marca compara las ofertas de sus competidores. ¿Qué actividad realiza?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Benchmarking.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Monitoreo de resultados.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Promoción de ventas.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Fidelización de clientes.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha respondido correctamente. Continúe fortaleciendo sus conocimientos sobre marketing digital.',
          mensaje_incorrecto:
            'Revise los conceptos y las estrategias del componente para fortalecer su comprensión.',
        },
        {
          id: 4,
          texto:
            '¿Qué condición favorece la creación de valor para el cliente?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Que el precio supere el beneficio percibido.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Que el diseño ignore las necesidades del mercado.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Que el beneficio percibido supere el precio.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto:
                'Que la comunicación sustituya los beneficios del producto.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha respondido correctamente. Continúe fortaleciendo sus conocimientos sobre marketing digital.',
          mensaje_incorrecto:
            'Revise los conceptos y las estrategias del componente para fortalecer su comprensión.',
        },
        {
          id: 5,
          texto:
            'Una marca busca aumentar el consumo de sus productos actuales entre sus clientes habituales. ¿Qué estrategia aplica?',
          imagen: require('@/assets/actividad/imagen5.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Desarrollo de mercados.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Desarrollo de productos.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Penetración de mercados.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Diversificación del portafolio.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha respondido correctamente. Continúe fortaleciendo sus conocimientos sobre marketing digital.',
          mensaje_incorrecto:
            'Revise los conceptos y las estrategias del componente para fortalecer su comprensión.',
        },
        {
          id: 6,
          texto:
            '¿Qué etapa del proceso de marketing permite determinar si las estrategias cumplen los objetivos?',
          imagen: require('@/assets/actividad/imagen6.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Monitoreo.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Identificación.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Investigación del entorno.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Diseño del producto.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha respondido correctamente. Continúe fortaleciendo sus conocimientos sobre marketing digital.',
          mensaje_incorrecto:
            'Revise los conceptos y las estrategias del componente para fortalecer su comprensión.',
        },
        {
          id: 7,
          texto:
            'Una tienda digital conserva el idioma elegido por cada usuario. ¿Qué tipo de cookie cumple esta función?',
          imagen: require('@/assets/actividad/imagen7.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'De publicidad comportamental.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'De análisis.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Publicitaria.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'De personalización.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Ha respondido correctamente. Continúe fortaleciendo sus conocimientos sobre marketing digital.',
          mensaje_incorrecto:
            'Revise los conceptos y las estrategias del componente para fortalecer su comprensión.',
        },
        {
          id: 8,
          texto:
            'Un informe presenta el número de sesiones por país. ¿Cuál es la dimensión?',
          imagen: require('@/assets/actividad/imagen8.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'El número de sesiones.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'El país.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'El total de usuarios.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'La cantidad de páginas consultadas.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha respondido correctamente. Continúe fortaleciendo sus conocimientos sobre marketing digital.',
          mensaje_incorrecto:
            'Revise los conceptos y las estrategias del componente para fortalecer su comprensión.',
        },
        {
          id: 9,
          texto: '¿Cuál es la finalidad de un KPI en marketing digital?',
          imagen: require('@/assets/actividad/imagen9.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Determinar el cumplimiento de los objetivos.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Clasificar los productos por su diseño.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Establecer los canales de distribución física.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Definir las características del empaque.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha respondido correctamente. Continúe fortaleciendo sus conocimientos sobre marketing digital.',
          mensaje_incorrecto:
            'Revise los conceptos y las estrategias del componente para fortalecer su comprensión.',
        },
        {
          id: 10,
          texto:
            'Una campaña genera ingresos de $3.000.000 con una inversión de $2.000.000. Según la fórmula del componente, ¿cuál es su ROI?',
          imagen: require('@/assets/actividad/imagen10.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: '150 %.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: '33 %.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: '50 %.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: '100 %.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha respondido correctamente. Continúe fortaleciendo sus conocimientos sobre marketing digital.',
          mensaje_incorrecto:
            'Revise los conceptos y las estrategias del componente para fortalecer su comprensión.',
        },
        {
          id: 11,
          texto:
            'El equipo de mercadeo segmenta e interpreta los datos recopilados de un sitio web. ¿Qué fase de la analítica digital desarrolla?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Medición.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Análisis.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Reporting.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Promoción.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha respondido correctamente. Continúe fortaleciendo sus conocimientos sobre marketing digital.',
          mensaje_incorrecto:
            'Revise los conceptos y las estrategias del componente para fortalecer su comprensión.',
        },
        {
          id: 12,
          texto:
            'Una empresa requiere identificar tendencias de búsqueda por región y periodo. ¿Qué herramienta del componente es pertinente?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Blogger.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'LinkedIn.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Hootsuite.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Google Trends.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Ha respondido correctamente. Continúe fortaleciendo sus conocimientos sobre marketing digital.',
          mensaje_incorrecto:
            'Revise los conceptos y las estrategias del componente para fortalecer su comprensión.',
        },
        {
          id: 13,
          texto:
            '¿Qué recurso reúne los KPI esenciales para determinar rápidamente si se cumplen los objetivos?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Catálogo de productos.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Formulario de suscripción.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Cronograma de publicaciones.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Cuadro de mando.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Ha respondido correctamente. Continúe fortaleciendo sus conocimientos sobre marketing digital.',
          mensaje_incorrecto:
            'Revise los conceptos y las estrategias del componente para fortalecer su comprensión.',
        },
        {
          id: 14,
          texto:
            'Una empresa registra las preferencias de sus clientes para enviarles ofertas acordes con sus intereses. ¿Qué elemento del Social CRM aplica?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Interactividad.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Personalización.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Distribución.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Medición de frecuencia.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha respondido correctamente. Continúe fortaleciendo sus conocimientos sobre marketing digital.',
          mensaje_incorrecto:
            'Revise los conceptos y las estrategias del componente para fortalecer su comprensión.',
        },
        {
          id: 15,
          texto:
            '¿Qué plataforma descrita en el componente permite gestionar publicaciones simultáneas en varias redes sociales?',
          imagen: require('@/assets/actividad/imagen5.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Google Trends.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Blogger.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Hootsuite.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'LinkedIn.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha respondido correctamente. Continúe fortaleciendo sus conocimientos sobre marketing digital.',
          mensaje_incorrecto:
            'Revise los conceptos y las estrategias del componente para fortalecer su comprensión.',
        },
        {
          id: 16,
          texto:
            'Una marca desea mejorar su posicionamiento en buscadores sin contratar anuncios pagos. ¿Qué estrategia resulta pertinente?',
          imagen: require('@/assets/actividad/imagen6.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'SEO.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'SEM mediante anuncios pagos.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Promoción de ventas.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Publicidad gráfica pagada.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha respondido correctamente. Continúe fortaleciendo sus conocimientos sobre marketing digital.',
          mensaje_incorrecto:
            'Revise los conceptos y las estrategias del componente para fortalecer su comprensión.',
        },
        {
          id: 17,
          texto: '¿Qué actividad caracteriza al SEM según el componente?',
          imagen: require('@/assets/actividad/imagen7.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Crear exclusivamente publicaciones orgánicas.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Gestionar anuncios pagos mediante palabras clave.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Organizar el inventario de la tienda virtual.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Aplicar encuestas de satisfacción posventa.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha respondido correctamente. Continúe fortaleciendo sus conocimientos sobre marketing digital.',
          mensaje_incorrecto:
            'Revise los conceptos y las estrategias del componente para fortalecer su comprensión.',
        },
        {
          id: 18,
          texto:
            'Una empresa publica contenidos útiles para captar clientes potenciales. ¿Qué momento del inbound marketing desarrolla?',
          imagen: require('@/assets/actividad/imagen8.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Atraer.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Conversar.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Seducir.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Monitorear.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha respondido correctamente. Continúe fortaleciendo sus conocimientos sobre marketing digital.',
          mensaje_incorrecto:
            'Revise los conceptos y las estrategias del componente para fortalecer su comprensión.',
        },
        {
          id: 19,
          texto:
            'Una marca utiliza formularios de suscripción y CRM para personalizar el contacto con prospectos. ¿Qué momento del inbound marketing aplica?',
          imagen: require('@/assets/actividad/imagen9.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Atraer.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Seducir.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Conversar.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Medir.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha respondido correctamente. Continúe fortaleciendo sus conocimientos sobre marketing digital.',
          mensaje_incorrecto:
            'Revise los conceptos y las estrategias del componente para fortalecer su comprensión.',
        },
        {
          id: 20,
          texto:
            '¿Qué elementos corresponden al cronograma y presupuesto del plan de marketing digital?',
          imagen: require('@/assets/actividad/imagen10.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Diseño del empaque, marca y variedad de productos.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Materias primas, maquinaria y procesos de fabricación.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Organigrama, perfiles laborales y contratación.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Frecuencia, indicadores, costo del impacto y CPM.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Ha respondido correctamente. Continúe fortaleciendo sus conocimientos sobre marketing digital.',
          mensaje_incorrecto:
            'Revise los conceptos y las estrategias del componente para fortalecer su comprensión.',
        },
      ],
      mensaje_final_aprobado:
        '¡Felicitaciones! Ha alcanzado al menos el 70 % de respuestas correctas. Continúe aplicando sus conocimientos en la formulación de planes de marketing digital.',
      mensaje_final_reprobado:
        'Aún no ha alcanzado el 70 % de respuestas correctas. Repase los contenidos del componente y realice nuevamente el cuestionario.',
    },
  }),
}
</script>
