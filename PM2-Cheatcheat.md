Here’s a list of commonly used **PM2 commands** to manage your Node.js applications efficiently:

---

### **Process Management**
1. **Start an Application**
   ```
   pm2 start app.js
   ```
   - Starts a Node.js application.
   - Add `--name <app-name>` to assign a custom name.
   - Example: `pm2 start app.js --name my-app`

2. **Stop an Application**
   ```
   pm2 stop <app-name|id>
   ```
   - Stops an application by name or ID.

3. **Restart an Application**
   ```
   pm2 restart <app-name|id>
   ```
   - Restarts an application.

4. **Delete an Application**
   ```
   pm2 delete <app-name|id>
   ```
   - Deletes an application from PM2's process list.

5. **List Running Applications**
   ```
   pm2 list
   ```
   - Displays a list of all managed processes.

6. **Show Application Details**
   ```
   pm2 describe <app-name|id>
   ```
   - Displays detailed information about a specific application.

7. **Reload Applications**
   ```
   pm2 reload <app-name|id>
   ```
   - Reloads the application without downtime (for cluster mode).

---

### **Monitoring and Logs**
1. **Monitor Applications**
   ```
   pm2 monit
   ```
   - Opens a live monitoring dashboard for CPU and memory usage.

2. **Show Logs**
   ```
   pm2 logs
   ```
   - Displays logs for all applications.
   - Add `--lines <number>` to limit the number of lines shown.
   - Example: `pm2 logs my-app --lines 100`

3. **Stream Logs for a Specific App**
   ```
   pm2 logs <app-name|id>
   ```

4. **Flush Logs**
   ```
   pm2 flush
   ```
   - Clears all log files.

5. **View Error Logs**
   ```
   pm2 logs --err
   ```

---

### **Application Configuration**
1. **Run Applications in Cluster Mode**
   ```
   pm2 start app.js -i max
   ```
   - Runs the app in cluster mode with the maximum number of CPU cores.

2. **Pass Environment Variables**
   ```
   pm2 start app.js --env production
   ```
   - Passes environment variables (e.g., `development`, `production`).

3. **Set Watch Mode**
   ```
   pm2 start app.js --watch
   ```
   - Restarts the app automatically on file changes.

4. **Set Max Memory**
   ```
   pm2 start app.js --max-memory-restart 200M
   ```
   - Restarts the app if memory usage exceeds the defined limit.

---

### **Startup and Persistence**
1. **Generate Startup Script**
   ```
   pm2 startup
   ```
   - Configures PM2 to start on system boot.

2. **Save Current Process List**
   ```
   pm2 save
   ```
   - Saves the current list of processes to be restored on reboot.

3. **Restore Saved Processes**
   ```
   pm2 resurrect
   ```
   - Restores the previously saved process list.

---

### **Advanced**
1. **Kill PM2**
   ```
   pm2 kill
   ```
   - Stops all processes and exits PM2.

2. **Check PM2 Version**
   ```
   pm2 --version
   ```

3. **Reset Application State**
   ```
   pm2 reset <app-name|id>
   ```
   - Clears the app’s restart counter and logs.

4. **Get Runtime Metrics**
   ```
   pm2 metrics
   ```
   - Displays detailed runtime metrics like CPU and memory usage.

---

### **Configuration Files**
1. **Start Using an Ecosystem File**
   ```
   pm2 start ecosystem.config.js
   ```
   - Starts apps defined in the PM2 configuration file.

2. **Generate an Ecosystem File**
   ```
   pm2 init
   ```
   - Creates a boilerplate `ecosystem.config.js` file for app configuration.

---

These commands provide robust management and monitoring for your Node.js applications in both development and production environments. Let me know if you need further details on any of these!