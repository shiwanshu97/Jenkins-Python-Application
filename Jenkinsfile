pipeline
{
    agent any
    stages
    {
        stage("Checkout Code")
        {
            steps
            {
                echo "Checking out code from GitHub"
                checkout scm
            }
        }
        stage("Install Dependencies")
        {
            steps
            {
                echo "Install requirements.txt file"
                sh 'python3 -m pip install -r requirements.txt'
            }
        }
        stage("Run Tests")
        {
            steps
            {
                echo "Running test file"
                sh 'python3 -m pytest test_app.py'
            }
        }
        stage("Build")
        {
            steps
            {
                echo "Building the application"
                sh 'python3 app.py'
            }
        }
    }
}
