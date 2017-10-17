Crear un form para wordpress

1) Dentro de la carpeta del template, crear una carpeta llamada custom_templates

2) Crear 3 directorios: actions (donde estarán las clases php), css (estilos), y js (validaciones por parte del cliente)

3) Generar archivo addpost_form.php

4) Dentro del functions.php que se encuentra en el directorio raíz, agregar un método 'add_custom_script()' con los correspondientes js que se usen. Luego agregar el método con el método add_custo_scripts add_action( 'wp_enqueue_scripts', 'add_custom_script' );

        function add_custom_script() {
            /*
            wp_register_script( 'FormValidation', '//cdnjs.cloudflare.com/ajax/libs/jquery-form-validator/2.3.26/jquery.form-validator.min.js', array(), false, true );
        	wp_enqueue_script ( 'FormValidation' );*/
        	
        	wp_register_script('google-hosted-jquery', '//ajax.googleapis.com/ajax/libs/jquery/1.10.2/jquery.min.js', false);
        	wp_enqueue_script('google-hosted-jquery');
            
            
            wp_register_script('custom_script', home_url() . '/wp-content/themes/twentyseventeen/custom_templates/js/your-script.js', array( 'jquery' ));
            wp_enqueue_script('custom_script');
            
            wp_register_script('validate_img', home_url() . '/wp-content/themes/twentyseventeen/custom_templates/js/validateimg.js', array( 'jquery' ));
            wp_enqueue_script('validate_img');
            
        	wp_register_script('jquery-validation-plugin', 'https://ajax.aspnetcdn.com/ajax/jquery.validate/1.11.1/jquery.validate.min.js', array('google-hosted-jquery'));
        	wp_enqueue_script('jquery-validation-plugin');
        
        } 

5) Crear una página y en plantilla elegir add_post_form. Este nombre hay que comentarlo en las primeras líneas del archivo addpost_form.php