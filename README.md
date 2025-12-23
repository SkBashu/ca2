# ca2
**first code**
package com.example.ca

import android.content.Intent
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.compose.foundation.layout.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.unit.dp
import com.example.ca.ui.theme.CaTheme

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            CaTheme {
                Scaffold { padding ->
                    FirstScreen(Modifier.padding(padding))
                }
            }
        }
    }
}

@Composable
fun FirstScreen(modifier: Modifier = Modifier) {
    val context = LocalContext.current
    var username by remember { mutableStateOf("") }
    var userType by remember { mutableStateOf("") }

    Column(
        modifier = modifier.fillMaxSize(),
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = Alignment.CenterHorizontally
    ) {

        OutlinedTextField(
            value = username,
            onValueChange = { username = it },
            label = { Text("Username") }
        )

        Spacer(modifier = Modifier.height(12.dp))

        OutlinedTextField(
            value = userType,
            onValueChange = { userType = it },
            label = { Text("User Type") }
        )

        Spacer(modifier = Modifier.height(20.dp))

        Button(onClick = {
            val intent = Intent(context, SecondActivity::class.java)
            intent.putExtra("username", username)
            intent.putExtra("usertype", userType)
            context.startActivity(intent)
        }) {
            Text("Go To Next Screen")
        }
    }
}
**second code**
package com.example.ca

import android.content.Intent
import android.net.Uri
import android.os.Bundle
import android.provider.Settings
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.compose.foundation.layout.*
import androidx.compose.material3.*
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.unit.dp
import com.example.ca.ui.theme.CaTheme

class SecondActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()

        val username = intent.getStringExtra("username") ?: "N/A"
        val userType = intent.getStringExtra("usertype") ?: "N/A"

        setContent {
            CaTheme {
                Scaffold { padding ->
                    SecondScreen(
                        username,
                        userType,
                        Modifier.padding(padding)
                    )
                }
            }
        }
    }
}

@Composable
fun SecondScreen(username: String, userType: String, modifier: Modifier = Modifier) {
    val context = LocalContext.current

    Column(
        modifier = modifier.fillMaxSize(),
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = Alignment.CenterHorizontally
    ) {

        Text("Transferred Data", style = MaterialTheme.typography.headlineSmall)
        Spacer(modifier = Modifier.height(8.dp))
        Text("Username: $username")
        Text("User Type: $userType")

        Spacer(modifier = Modifier.height(20.dp))

        Button(onClick = {
            val intent = Intent(Intent.ACTION_VIEW)
            intent.data = Uri.parse("market://details?id=com.android.vending")
            context.startActivity(intent)
        }) { Text("Open Play Store") }

        Spacer(modifier = Modifier.height(8.dp))

        Button(onClick = {
            val intent = Intent(Intent.ACTION_VIEW)
            intent.data = Uri.parse("https://wa.me/")
            context.startActivity(intent)
        }) { Text("Open WhatsApp") }

        Spacer(modifier = Modifier.height(8.dp))

        Button(onClick = {
            val intent = Intent(Intent.ACTION_SENDTO)
            intent.data = Uri.parse("mailto:example@gmail.com")
            intent.putExtra(Intent.EXTRA_SUBJECT, "Hello")
            intent.putExtra(Intent.EXTRA_TEXT, "Mail from Compose")
            context.startActivity(intent)
        }) { Text("Send an Email") }

        Spacer(modifier = Modifier.height(8.dp))

        Button(onClick = {
            val intent = Intent(Intent.ACTION_SENDTO)
            intent.data = Uri.parse("smsto:9876543210")
            intent.putExtra("sms_body", "Hello from Compose")
            context.startActivity(intent)
        }) { Text("Send SMS") }

        Spacer(modifier = Modifier.height(8.dp))

        Button(onClick = {
            val intent = Intent(Settings.ACTION_SETTINGS)
            context.startActivity(intent)
        }) { Text("Open Device Settings") }
    }
}
