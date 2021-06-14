HashAlgorithms Function Example Project:

using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using CryptoPrivacy;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace CryptoPrivacyLibraryTest
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void button1_Click(object sender, EventArgs e)
        {
            HashingAlgorithms Hashing = new HashingAlgorithms();
            string TheHash = Hashing.HashingSHA256("this will be hashed!");
            textBox1.Text = TheHash;
        }
    }
}