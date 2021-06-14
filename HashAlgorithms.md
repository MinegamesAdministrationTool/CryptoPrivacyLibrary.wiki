HashAlgorithms Function Example:
        
        using CryptoPrivacy;

        private void button1_Click(object sender, EventArgs e)
        {
            HashingAlgorithms Hashing = new HashingAlgorithms();
            string TheHash = Hashing.HashingSHA256("this will be hashed!");
            textBox1.Text = TheHash;
        }

and a to Hash a file you can use:

        using CryptoPrivacy;

        private void button1_Click(object sender, EventArgs e)
        {
            HashingAlgorithms Hashing = new HashingAlgorithms();
            string TheHash = Hashing.FileHashingSHA256("FilePath");
            textBox1.Text = TheHash;
        }