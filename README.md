using System;
using System.IO;

namespace TareaLibros
{
    class Program
    {
        static void Main(string[] args)
        {
            Libros[] libros = new Libros[5];

            // ---- Captura de datos por teclado ----
            for (int i = 0; i < libros.Length; i++)
            {
                Console.WriteLine("----- Libro " + (i + 1) + " -----");
                libros[i] = new Libros();

                Console.Write("Codigo: ");
                libros[i].Codigo = Console.ReadLine();

                Console.Write("Titulo: ");
                libros[i].Titulo = Console.ReadLine();

                Console.Write("Autor: ");
                libros[i].Autor = Console.ReadLine();

                Console.Write("Anio: ");
                libros[i].Anio = int.Parse(Console.ReadLine());

                Console.Write("Editorial: ");
                libros[i].Editorial = Console.ReadLine();

                Console.Write("Numero de paginas: ");
                libros[i].NumeroPaginas = int.Parse(Console.ReadLine());

                Console.WriteLine();
            }

            // ---- Mostrar en pantalla ----
            Console.WriteLine("========== DATOS DE LOS LIBROS ==========");
            for (int i = 0; i < libros.Length; i++)
            {
                Console.WriteLine();
                Console.WriteLine("Libro " + (i + 1));
                Console.WriteLine("-------------------------");
                libros[i].Mostrar();
            }

            // ---- Guardar en archivo de texto ----
            string ruta = Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "libros.txt");

            using (StreamWriter archivo = new StreamWriter(ruta))
            {
                archivo.WriteLine("CODIGO;TITULO;AUTOR;ANIO;EDITORIAL;PAGINAS");
                for (int i = 0; i < libros.Length; i++)
                {
                    archivo.WriteLine(libros[i].ALinea());
                }
            }

            Console.WriteLine();
            Console.WriteLine("Datos guardados en: " + ruta);
            Console.WriteLine("Presione una tecla para salir...");
            Console.ReadKey();
        }
    }
}