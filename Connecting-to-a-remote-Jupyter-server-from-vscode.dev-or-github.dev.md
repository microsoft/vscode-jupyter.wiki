You can connect to a remote Jupyter server from vscode.dev by going into the Kernel Picker of a Notebook and then selecting `Select Kernel -> Existing Jupyter Server` and then entering the Url 

When this quick pick comes up, pick 'Existing Jupyter Server':  
![Screenshot 2023-04-06 at 05 50 34](https://user-images.githubusercontent.com/1948812/230191796-3e58810d-c379-4826-8cbc-16fa6b7cda21.png)

On the next step, enter the URI of your Jupyter server:  
![Screenshot 2023-04-06 at 05 50 41](https://user-images.githubusercontent.com/1948812/230192116-f5a0b562-c5d9-4ac0-a714-274f8dce3158.png)

This should then allow you to pick a kernel from your jupyter server when opening a notebook:

![image](https://user-images.githubusercontent.com/19672699/167695565-2789ab5f-d9b2-455b-8dc3-6b578fb8fe5c.png)

## Starting your own server 

If you're starting this server yourself, there are some special requirements to get it to work in the browser:

### Allow_origin

The server has to be started with an 'allow_origin' or 'allow_origin_pat' to allow a browser to connect. 

For vscode.dev (github.dev), this origin is special. You'd start your server with either of the following:

`jupyter notebook --no-browser --NotebookApp.allow_origin='*'`

or the following for vscode.dev:

`jupyter notebook --no-browser --NotebookApp.allow_origin_pat=https://.*vscode-cdn\.net` . 


Using `https://vscode.dev` as the allow_origin doesn't work because vscode.dev (github.dev) doesn't run extensions at the same URL as the UI. This is a security measure to prevent extensions on different tabs from talking to each other.

If you have the wrong `allow_origin` set, the Developer Tools console on the browser will show something like so:

![image](https://user-images.githubusercontent.com/19672699/167733169-3de1ed26-a4b7-4289-9af7-5b67b14ecdab.png)


### Allow Access to Private Networks

If Jupyter Server is running on your local machine, your browser might prevent access to this locally running Jupyter application from public websites such as vscode.dev/github.dev.  
To address this, the following setting would also need to be configured in the configuration file.

* Create the configuration file as per the Jupyter Lab documentation 
    * Run the following command in the terminal `python -m jupyter notebook --generate-config or jupyter notebook --generate-config`
    * The full path to the generated configuration file will be printed in the terminal
* Edit the configuration file to add the following section
```jsonc
c.ServerApp.tornado_settings = {
    'headers': {
        'Access-Control-Allow-Private-Network': 'true',
    },
}
```

You can learn more about the need for this header here [Private Network Access: introducing preflights](https://developer.chrome.com/blog/private-network-access-preflight/)

### Certificate Trust issues

If you're using https, the certificate provided must be trusted by the browser. When this error occurs, the jupyter extension just receives unable to fetch. You can see the results in the network tab for Developer Tools:

![image](https://user-images.githubusercontent.com/19672699/167735556-78dfce1f-fb71-4410-8979-c210e052dcf3.png)

The way to enable an untrusted certificate is to open the jupyter server's URI in the browser. It should show something like so:

![image](https://user-images.githubusercontent.com/19672699/167696204-f90ed961-af6e-4142-9668-8364e2e6fa12.png)

If you trust the server (maybe because it's your local machine), you can add this untrusted certificate to the browser. If you reconnect from vscode.dev (github.dev) after that point, it should work.

### Logging an issue
If the URL for the server works in the browser, but you still cannot connect, please log an [issue](https://github.com/microsoft/vscode-jupyter/issues/new/choose).
