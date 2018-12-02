## Welcome to Brick/UI

With Brick/Ui you will be able to generate html tags objects .

      
    use Brick\Ui\{SubmitButton,TextInput,Form};

        $txtInput = new TextInput();
        $txtInput->setAttribute("placeholder","input text");
        $form = new Form();
        $form->addElement($txtInput);
        
        $submitButton = new SubmitButton("Valider");
        $form->addElement($submitButton);
        
        
   work in progress .....
