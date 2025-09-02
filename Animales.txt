import java.util.Scanner;

public class Animales {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

  
        String[] nombres = new String[50];
        String[] categorias = new String[50];
        double[] precios = new double[50];
        int[] cantidades = new int[50];
        boolean[] adoptables = new boolean[50];
        int total = 14;
 
        nombres[0] = "Perro";          categorias[0] = "Mamífero"; precios[0] = 500; cantidades[0] = 5; adoptables[0] = true;
        nombres[1] = "Gato";           categorias[1] = "Mamífero"; precios[1] = 300; cantidades[1] = 3; adoptables[1] = true;
        nombres[2] = "Loro";           categorias[2] = "Mamífero"; precios[2] = 200; cantidades[2] = 2; adoptables[2] = true;
        nombres[3] = "Conejo";         categorias[3] = "Mamífero"; precios[3] = 150; cantidades[3] = 4; adoptables[3] = true;
        nombres[4] = "pit bul";        categorias[4] = "Mamífero"; precios[4] = 100; cantidades[4] = 10; adoptables[4] = false;
        nombres[5] = "gato angora";    categorias[5] = "Mamífero"; precios[5] = 500; cantidades[5] = 5; adoptables[5] = true;
        nombres[6] = "gato pallaso";   categorias[6] = "Mamífero"; precios[6] = 300; cantidades[6] = 3; adoptables[6] = true;
        nombres[7] = "perro salchicha";categorias[7] = "Mamífero"; precios[7] = 200; cantidades[7] = 2; adoptables[7] = true;
        nombres[8] = "gato salchi";    categorias[8] = "Mamífero"; precios[8] = 150; cantidades[8] = 4; adoptables[8] = true;
        nombres[9] = "perro ruso";     categorias[9] = "Mamífero"; precios[9] = 100; cantidades[9] = 10; adoptables[9] = false;
        nombres[10] = "gato ruso";     categorias[10] = "Mamífero"; precios[10] = 500; cantidades[10] = 5; adoptables[10] = true;
        nombres[11] = "Gato chino";    categorias[11] = "Mamífero"; precios[11] = 300; cantidades[11] = 3; adoptables[11] = true;
        nombres[12] = "perro chino";   categorias[12] = "Mamífero"; precios[12] = 200; cantidades[12] = 2; adoptables[12] = true;
        nombres[13] = "gato rallas";   categorias[13] = "Mamífero"; precios[13] = 150; cantidades[13] = 4; adoptables[13] = true;
        nombres[14] = "gato japones";  categorias[14] = "Mamífero"; precios[14] = 100; cantidades[14] = 10; adoptables[14] = false;
       
        System.out.println("===== LOGIN =====");
        System.out.print("1.Cliente/");
        System.out.print("2.Admin: ");
        int rol = sc.nextInt();

        if (rol == 1) {
           
            int opcion;
            do {
                System.out.println("\n===== MENÚ CLIENTE =====");
                System.out.println("1. Comprar Mascota");
                System.out.println("2. Ver Mascotas");
                System.out.println("3. Pedido de Mascota");
                System.out.println("4. Comprar Accñesorio");
                System.out.println("5. Adoptar");
                System.out.println("6. Salir");
                System.out.print("Seleccione opción: ");
                opcion = sc.nextInt();

                switch (opcion) {
                    case 1:
                        System.out.println("--- COMPRAR MASCOTA ---");
                        for (int i = 0; i < total; i++) {
                            System.out.println((i+1)+". "+nombres[i]+" - "+categorias[i]+" - Q"+precios[i]+" - stock:"+cantidades[i]);
                        }
                        System.out.print("Seleccione número: ");
                        int compra = sc.nextInt()-1;
                        if (compra>=0 && compra<total && cantidades[compra]>0) {
                            cantidades[compra]--;
                            System.out.println("Has comprado un "+nombres[compra]);
                        } else {
                            System.out.println("Opción inválida o sin stock.");
                        }
                        break;

                    case 2:
                        System.out.println("--- VER MASCOTAS ---");
                        for (int i = 0; i < total; i++) {
                            System.out.println((i+1)+". "+nombres[i]+" - "+categorias[i]+" - Q"+precios[i]+" - stock:"+cantidades[i]);
                        }
                        break;

                    case 3:
                        System.out.println("--- PEDIDO DE MASCOTA ---");
                        System.out.print("Escriba el nombre de la mascota que desea encargar: ");
                        String pedido = sc.next();
                        System.out.println("Pedido realizado: "+pedido+". Le avisaremos cuando esté disponible.");
                        break;

                    case 4:
                        System.out.println("--- COMPRAR ACCESORIO ---");
                        System.out.println("Ejemplo: Correa, Jaula, Juguete...");
                        System.out.print("Ingrese accesorio: ");
                        String acc = sc.next();
                        System.out.println("Ha comprado: "+acc);
                        break;

                    case 5:
                        System.out.println("--- ADOPTAR MASCOTA ---");


                        for (int i = 0; i < total; i++) {
                            if (adoptables[i]) {
                                System.out.println((i+1)+". "+nombres[i]+" - "+categorias[i]);
                            }
                        }
                        System.out.print("Seleccione número: ");
                        int adop = sc.nextInt()-1;
                        if (adop>=0 && adop<total && adoptables[adop] && cantidades[adop]>0) {
                            cantidades[adop]--;
                            System.out.println("¡Has adoptado un "+nombres[adop]+"!");
                        } else {
                            System.out.println("No se puede adoptar esa opción.");
                        }
                        break;

                    case 6:
                        System.out.println("Saliendo...");
                        break;

                    default:
                        System.out.println("Opción inválida.");
                }
            } while (opcion!=6);

        } else if (rol == 2) {
        
            int opcion;
            do {
                System.out.println("\n===== MENÚ ADMIN =====");
                System.out.println("1. Agregar animal");
                System.out.println("2. Modificar animal");
                System.out.println("3. Eliminar animal");
                System.out.println("4. Mostrar todos los animales");
                System.out.println("5. Salir");
                System.out.print("Seleccione opción: ");
                opcion = sc.nextInt();

                switch (opcion) {
                    case 1:
                        System.out.print("Nombre: ");
                        nombres[total] = sc.next();
                        System.out.print("Categoría: ");
                        categorias[total] = sc.next();
                        System.out.print("Precio: ");
                        precios[total] = sc.nextDouble();
                        System.out.print("Cantidad: ");
                        cantidades[total] = sc.nextInt();
                        System.out.print("¿Es adoptable? (1=Sí, 0=No): ");
                        adoptables[total] = sc.nextInt()==1;
                        total++;
                        System.out.println("Animal agregado.");
                        break;

                    case 2:
                        for (int i = 0; i < total; i++) {
                            System.out.println((i+1)+". "+nombres[i]+" - Q"+precios[i]+" - stock:"+cantidades[i]);
                        }
                        System.out.print("Seleccione número a modificar: ");
                        int mod = sc.nextInt()-1;
                        if (mod>=0 && mod<total) {
                            System.out.print("Nuevo precio: ");
                            precios[mod] = sc.nextDouble();
                            System.out.print("Nueva cantidad: ");
                            cantidades[mod] = sc.nextInt();
                            System.out.println("Animal modificado.");
                        }
                        break;

                    case 3:
                        for (int i = 0; i < total; i++) {
                            System.out.println((i+1)+". "+nombres[i]);
                        }
                        System.out.print("Seleccione número a eliminar: ");
                        int elim = sc.nextInt()-1;
                        if (elim>=0 && elim<total) {
                            for (int j=elim; j<total-1; j++) {
                                nombres[j]=nombres[j+1];
                                categorias[j]=categorias[j+1];
                                precios[j]=precios[j+1];
                                cantidades[j]=cantidades[j+1];
                                adoptables[j]=adoptables[j+1];
                            }
                            total--;
                            System.out.println("Animal eliminado.");
                        }
                        break;

                    case 4:
                        for (int i = 0; i < total; i++) {
                            System.out.println((i+1)+". "+nombres[i]+" - "+categorias[i]+" - Q"+precios[i]+" - stock:"+cantidades[i]);
                        }
                        break;

                    case 5:
                        System.out.println("Saliendo del admin...");
                        break;

                    default:
                        System.out.println("Opción inválida.");
                }
            } while (opcion!=5);
        } else {
            System.out.println("Rol inválido.");
        }
    }
}