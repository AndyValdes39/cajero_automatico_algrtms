		Algoritmo  Cajero_automatico
		Definir usuario Como entero;;
		Definir monto, retiro Como Real;
		DEfinir Saldo Como Real;
		Definir respuesta Como Caracter;
		Definir salida Como Caracter;
		Definir respuesta_si Como Caracter;
	
	
		respuesta <- "No";
		salida <- "Salir";
	
		Saldo <- 10000;
		Repetir

		Escribir " Bienvenido al cajero";
		Escribir "Elija una opcion";
		Escribir "1. Retirar dinero";
		Escribir "2. Salir";
		Leer usuario;
		Segun usuario Hacer
			
			1: 
				
					
				
					
					Escribir " ¿Cuanto dinero va a retirar?';
					Leer retiro;
					
				Escribir "¿Esta seguro? (Si/No)";
				Leer respuesta;
				
				Si respuesta = "No" Entonces
					Escribir "Salir";
					Leer salida;
					
					Si salida = "Salir" Entonces
						Escribir "Vuelva pronto!";
						
					FinSi
				FinSi
			
			
				Si respuesta = "Si" Entonces
					Escribir "Procediendo...";
					Escribir "Retire su dinero";
				FinSi
				
				Si retiro <= Saldo Entonces
					Saldo <- Saldo - retiro;
					
					
					Escribir "  Gracias por usar el cajero!!";
					
				SiNo
					Escribir "Fondos insuficientes";
					 
				FinSi
				
			2:
				Escribir "Vuelva cuando quiera!";
				
			
				
				
		FinSegun
		
		Si usuario > 2 Entonces
			Escribir " Opcion invalida. Por favor, seleccione una nueva";
		
		FinSi
		
		
		
		
		
		
	Hasta Que usuario = 2

		FinAlgoritmo
		
	





//Diagrama de Flujo en Mermaid


	flowchart TB
		n1(["Bienvenido al cajero"]) --> n2["Opciones disponibles"]
		n2 --> n5["Otro"] & n13["Retirar"] & n14["Salir"]
		n5 --> n6["Opcion invalida"]
		n6 --> n1
		n7["¿Esta seguro?"] --> n15["Si"] & n16["No"]
		n9["Retire su dinero"] --> n3(["Vuelva pronto!"])
		n11["Fondos insuficientes"] --> n3
		n12["Salir"] --> n3
		n14 --> n12
		n16 --> n12
		n13 --> n17["Cantidad de dinero"]
		n17 --> n7
		n15 --> n18["Procesando"]
		n18 --> n11
		n18 --> n9

		n2@{ shape: diam}
		n5@{ shape: rect}
		n13@{ shape: text}
		n14@{ shape: text}
		n6@{ shape: rect}
		n7@{ shape: diam}
		n15@{ shape: text}
		n16@{ shape: text}
		n9@{ shape: rect}
		n11@{ shape: rect}
		n12@{ shape: rect}
		n17@{ shape: lean-r}
		n18@{ shape: cyl}



![Captura de pantalla](diagrama/Diagrama.png)