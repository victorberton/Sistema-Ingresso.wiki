Cadastrar:

import android.content.Intent;
import android.os.Bundle;
import android.support.v7.app.AppCompatActivity;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.Toast;

public class Cadastrar extends AppCompatActivity {
    EditText uLogin;
    EditText uSenha;
    EditText uNome;
    EditText uSobrenome;
    EditText uIdade;
    EditText uEmail;

    Button uCadastrar;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_cadastrar);

        uLogin = (EditText) findViewById(R.id.uLogin);
        uSenha = (EditText) findViewById(R.id.uSenha);
        uNome = (EditText) findViewById(R.id.uNome);
        uSobrenome = (EditText) findViewById(R.id.uSobrenome);
        uIdade = (EditText) findViewById(R.id.uIdade);
        uEmail = (EditText) findViewById(R.id.uEmail);

        uCadastrar = (Button) findViewById(R.id.uCadastrar);
        uCadastrar.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                mMain(view);
            }
        });
    }


    public void mMain(View view){
        if(uLogin.getText().toString().isEmpty()){
            Toast.makeText(getApplicationContext(), "Preencha o campo USUARIO", Toast.LENGTH_SHORT).show();
        } else if(uSenha.getText().toString().isEmpty()){
            Toast.makeText(getApplicationContext(), "Preencha o campo SENHA", Toast.LENGTH_SHORT).show();
        } else if(uNome.getText().toString().isEmpty()){
            Toast.makeText(getApplicationContext(), "Preencha o campo NOME", Toast.LENGTH_SHORT).show();
        } else if(uSobrenome.getText().toString().isEmpty()){
            Toast.makeText(getApplicationContext(), "Preencha o campo SOBRENOME", Toast.LENGTH_SHORT).show();
        } else if(uIdade.getText().toString().isEmpty()){
            Toast.makeText(getApplicationContext(), "Preencha o campo IDADE", Toast.LENGTH_SHORT).show();
        } else if(uEmail.getText().toString().isEmpty()){
            Toast.makeText(getApplicationContext(), "Preencha o campo EMAIL", Toast.LENGTH_SHORT).show();
        } else {
            Toast.makeText(getApplicationContext(), "Cadastro realizado com sucesso!", Toast.LENGTH_SHORT).show();
            Intent intentMain = new Intent(Cadastrar.this, MainActivity.class);
            startActivity(intentMain);
        }
    }
}



Realizar Login:

import android.content.Intent;
import android.os.AsyncTask;
import android.os.Bundle;
import android.support.v7.app.AppCompatActivity;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.Toast;

public class MainActivity extends AppCompatActivity {
    Button cLogar;
    Button cCadastrar;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        cLogar = (Button) findViewById(R.id.cLogar);
        cLogar.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                Logar(view);
            }
        });

        cCadastrar = (Button) findViewById(R.id.cCadastrar);
        cCadastrar.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                CadastrarUsuario(view);
            }
        });
    }


    public void CadastrarUsuario(View view){
        Intent intentCadastrar = new Intent(MainActivity.this, Cadastrar.class);
        startActivity(intentCadastrar);
    }

    public void Logar(View v){
        EditText usuario = (EditText)findViewById(R.id.cLogin);
        EditText senha = (EditText)findViewById(R.id.cSenha);
        Thread t = new Thread(MainActivity.this);
        t.execute("usuario="+usuario.getText()+"&senha="+senha.getText());
    }
}


