1. Usamos el proyecto anterior que contiene 2 activitys con fragments.

2. Creamos un boton y textview y le damos sus respectivas ids para cada fragment.

3. Creamos un objeto de tipo Intent en el main activity fragment que envie un texto al texview del fragment2.
Usamos el método onActivityResult.

4. Definimos _String str=getActivity().getIntent().getStringExtra("llamarActivity1");_ 
, esto hace que si la 1 Activity se ha comunicado podamos enviarle el texto que tenemos en el Intent de la segunda.

5. Desde el Intent le enviamos un texto desde la 2 activity y si el RESULT_OK es correcto,nos mandara el texto a un textview de la primera activity al finalizar la segunda actividad.