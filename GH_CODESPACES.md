# GitHub Codespaces Setup

Complete GitHub Codespaces configuration for the Dagster + dbt + Snowflake Demo project.

## 🚀 Quick Start

1. **Open in Codespaces**: Click "Code" → "Codespaces" → "Create codespace on main"

2. **Wait for Setup**: The setup script runs automatically (~3-5 minutes)

3. **Add Snowflake key at the path .ssh/snowflake/rsa_key.p8**

Key is provided by contacting the repo owner: pro@rougeot-ant.one
Put it in `.ssh/snowflake/rsa_key.p8` folder of the repo.

4. **Configure**:
   ```bash
   export SNOWFLAKE_ACCOUNT=ob78223.europe-west3.gcp && export SNOWFLAKE_USER=TONYENGINEERING && export SNOWFLAKE_ROLE=ACCOUNTADMIN && export SNOWFLAKE_DATABASE=MY_COMPANY_DATA && export SNOWFLAKE_WAREHOUSE=COMPUTE_WH && export SNOWFLAKE_SCHEMA=PUBLIC
   ```
   
   in the root folder:
   ```bash
   source venv/bin/activate
   ```

5. **Test the connection with Snowflake**:
   ```bash
   cd dbt_demo
   dbt debug --target prod
   ```

6. **Run Dagster UI**:
   ```bash
   cd dagster-demo
   dagster dev
   ```

   if dagster cli not available: `pip install .`

7. **Materialize assets in the UI**

- Assets > View assets lineage > Materialize All > For a quick run select "Latest" in the partition selection

