# clientes

using System;
using System.Windows.Forms;
using Models;
using Services;

namespace WindowsFormsApp1
{
    public partial class Form1 : Form
    {
        int? IDEdit = null;

        ClientesService services = new ClientesService();
        public Form1()
        {
            InitializeComponent();
            services.createTable();
        }

        private void Form1_Load(object sender, EventArgs e)
        {
            
             var lis =  services.getClientes();
            dataGridView1.DataSource = lis;


            if (!dataGridView1.Columns.Contains("Eliminar"))
            {
                DataGridViewButtonColumn btnEliminar = new DataGridViewButtonColumn();
                btnEliminar.Name = "Eliminar";
                btnEliminar.HeaderText = "Eliminar";
                btnEliminar.Text = "Eliminar";
                btnEliminar.UseColumnTextForButtonValue = true;

                dataGridView1.Columns.Add(btnEliminar);
            }

            if (!dataGridView1.Columns.Contains("Editar"))
            {
                DataGridViewButtonColumn btnEditar = new DataGridViewButtonColumn();
                btnEditar.Name = "Editar";
                btnEditar.HeaderText = "Editar";
                btnEditar.Text = "Editar";
                btnEditar.UseColumnTextForButtonValue = true;

                dataGridView1.Columns.Add(
                    btnEditar);


            }


        }

        private void btnGuardar_Click(object sender, EventArgs e)
        {
            Cliente cliente = new Cliente();

            cliente.nombre = nombreTxt.Text;
            cliente.apellido = apellidoTxt.Text;
            cliente.dni = dniTxt.Text;
            cliente.email = EmailTxt.Text;
            cliente.telefono = TelefonoTxt.Text;

            if (IDEdit == null)
            {
                
                if (services.createCliente(cliente))
                {
                    MessageBox.Show("Nuevo cliente agregado");
                }
                else
                {
                    MessageBox.Show("Error al crear cliente");
                }
            }
            else
            {
                
                cliente.ID = IDEdit.Value;
                services.editarCliente(cliente);
                MessageBox.Show("Cliente actualizado");

                IDEdit = null; 
            }

            limpiar();
        }


        private void dataGridView1_CellContentClick(object sender, DataGridViewCellEventArgs e)
        {
            if (e.RowIndex < 0)
                return;

            if (dataGridView1.Columns[e.ColumnIndex].Name == "Eliminar")
            {
                string ID = dataGridView1.Rows[e.RowIndex]
                    .Cells["ID"].Value.ToString();

                DialogResult confirm = MessageBox.Show(
                    "Eliminar al cliente?",
                    "Indique su respuesta",
                    MessageBoxButtons.YesNo,
                    MessageBoxIcon.Warning
                );

                if (confirm == DialogResult.Yes)
                {
                    services.eliminarCliente(ID);
                    limpiar();
                }
            }

            if (dataGridView1.Columns[e.ColumnIndex].Name == "Editar")
            {
                IDEdit = Convert.ToInt32(
                dataGridView1.Rows[e.RowIndex].Cells["ID"].Value);




                nombreTxt.Text = dataGridView1.Rows[e.RowIndex]
                    .Cells["nombre"].Value.ToString();



                apellidoTxt.Text = dataGridView1.Rows[e.RowIndex]
                    .Cells["apellido"].Value.ToString();


                dniTxt.Text = dataGridView1.Rows[e.RowIndex]
                    .Cells["dni"].Value.ToString();



                EmailTxt.Text = dataGridView1.Rows[e.RowIndex]
                    .Cells["email"].Value.ToString();


                TelefonoTxt.Text = dataGridView1.Rows[e.RowIndex]
                    .Cells["telefono"].Value.ToString();
            }

        }


        private void limpiar()
        {
            dataGridView1.DataSource = null;
            dataGridView1.DataSource = services.getClientes();
        }





        using System;
using System.Collections.Generic;
using System.Data;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using Models;
using Services.Handlers;



namespace Services
{
    public class ClientesService
    {


        public void createTable()
        {
           
            string query = @"CREATE TABLE clientes_fisicos (
          ID INTEGER PRIMARY KEY AUTOINCREMENT,
          nombre TEXT,
          apellido TEXT,
          dni TEXT,
          email TEXT,
          telefono TEXT
    );";

            SqliteHandler.Exec(query);
        }

        public bool createCliente(Cliente cliente)
        {
            if (userExist(cliente.dni)){
                return false;
            }

            string query = $@"INSERT INTO clientes_fisicos (nombre,apellido,dni,email,telefono)
                    VALUES ('{cliente.nombre}','{cliente.apellido}','{cliente.dni}','{cliente.email}','{cliente.telefono}')
                        ";

            SqliteHandler.Exec(query);
            return true;
        }

        public bool userExist(string dni)
        {
            
            string query = $@"SELECT COUNT(*) FROM clientes_fisicos WHERE dni = '{dni}'";

            var result = SqliteHandler.GetScalar(query);


            return result != "0";
        }


        public DataTable getClientes()
        {
            string query = @"SELECT ID , nombre , apellido ,dni, email , telefono FROM clientes_fisicos";
            var list = SqliteHandler.GetDt(query);


            return list;
        }


        public void eliminarCliente(string ID)
        {
            string query = $@"DELETE FROM clientes_fisicos WHERE ID = '{ID}'";

            SqliteHandler.Exec(query);

        }


        public void editarCliente(Cliente cliente)
        {
            string query = $@"UPDATE clientes_fisicos 
                            SET nombre = '{cliente.nombre}',
                                apellido = '{cliente.apellido}',
                                dni = '{cliente.dni}',
                                email = '{cliente.email}',
                                telefono = '{cliente.telefono}'
                             WHERE ID = '{cliente.ID}';
                                ";

            SqliteHandler.Exec(query);
        }



    }
}

using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Models
{
    public class Cliente
    {

        public int ID { get; set; }
        public string nombre { get; set; }

        public string apellido { get; set; }

        public string dni { get; set; }

        public string email { get; set; }

        public string telefono { get; set; }



    }

}


    }
} 
