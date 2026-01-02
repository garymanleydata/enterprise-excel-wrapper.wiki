Getting Started with Enterprise Excel WriterThis guide walks through setting up the necessary infrastructure in Microsoft Fabric (or your local environment) to start generating standardized reports.1. PrerequisitesMicrosoft Fabric Workspace (or local Python environment).Lakehouse to store configuration tables.Python Libraries: pandas, xlsxwriter, matplotlib, seaborn (Standard in Fabric runtimes).2. Lakehouse Setup (SQL)You need two tables in your Warehouse or Lakehouse to drive the reporting engine. Run these SQL scripts in your Fabric SQL Endpoint.A. The Configuration Table (report_config)This table controls the look and feel (colors, fonts, logos) for different report profiles (e.g., "Finance_Internal" vs "Client_External").CREATE TABLE report_config (
    profile_name VARCHAR(100),
    component    VARCHAR(50),
    setting_key  VARCHAR(100),
    setting_value VARCHAR(255)
);

-- Insert a Standard Profile ('GaryTest')
INSERT INTO report_config (profile_name, component, setting_key, setting_value) VALUES 
-- Global Settings
('GaryTest', 'Global', 'primary_colour', '#4B0082'),
('GaryTest', 'Global', 'hide_gridlines', '2'), -- 2 = Hide on screen & print
('GaryTest', 'Global', 'default_date_format', 'dd/mm/yyyy'),

-- Header Styles
('GaryTest', 'Header', 'font_size', '20'),
('GaryTest', 'Header', 'font_colour', '#4B0082'),

-- Logo Settings
('GaryTest', 'Logo', 'path', '/lakehouse/default/Files/assets/logo.png'),
('GaryTest', 'Logo', 'width_scale', '0.5'),

-- Special Components
('GaryTest', 'Warning', 'bg_colour', '#CC0000'), -- Red for banners
('GaryTest', 'Guidance', 'bg_colour', '#E8EDEE'); -- Grey for definitions
B. The Data Dictionary (data_dictionary)This table maps your technical column names (e.g., sum_net_rev) to business friendly names (e.g., Net Revenue (£)) and defines specific Excel number formats.CREATE TABLE data_dictionary (
    column_name        VARCHAR(100), -- Technical Name in DataFrame
    display_name       VARCHAR(100), -- Business Name for Excel Header
    column_description VARCHAR(500), -- Description for Appendix
    excel_format       VARCHAR(50)   -- Optional: Custom Excel format string (e.g. #,##0 "kg")
);

INSERT INTO data_dictionary (column_name, display_name, column_description, excel_format) VALUES 
('region_name', 'Region', 'Geographical operational area.', NULL),
('total_sales', 'Total Sales (£)', 'Gross sales before tax.', '£#,##0.00'),
('efficiency',  'Efficiency %', 'Operational output ratio.', '0.0%'),
('weight_kg',   'Total Weight', 'Total shipping weight.', '#,##0 "kg"');
3. Fabric Notebook Setup (PySpark)In your Fabric notebook, you need a helper function to read these configurations into the dictionary format the Writer expects.Config Provider HelperAdd this to your utility notebook or library:from pyspark.sql import SparkSession

def fGetReportConfig(vProfileName):
    """
    Reads report_config table and returns a nested dictionary.
    """
    # 1. Read from Lakehouse Table
    dfConfig = spark.sql(f"""
        SELECT component, setting_key, setting_value 
        FROM report_config 
        WHERE profile_name = '{vProfileName}'
    """)
    
    # 2. Convert to Nested Dictionary
    # Structure: {'Global': {'primary_colour': '#...'}, 'Header': {...}}
    vConfigDict = {}
    vRows = dfConfig.collect() # Collect to driver (config is small)
    
    for row in vRows:
        vComp = row['component']
        vKey = row['setting_key']
        vVal = row['setting_value']
        
        if vComp not in vConfigDict:
            vConfigDict[vComp] = {}
        
        vConfigDict[vComp][vKey] = vVal
        
    if not vConfigDict:
        raise ValueError(f"Profile '{vProfileName}' not found in report_config table.")
        
    return vConfigDict
4. Generating a ReportHere is the standard pattern for a report controller notebook.# 1. Imports
import sys
sys.path.append("/lakehouse/default/Files/src") # Adjust path to your uploaded src folder
from enterprise_writer import EnterpriseExcelWriter

# 2. Load Config & Dictionary
vConfig = fGetReportConfig('GaryTest')
dfDict = spark.sql("SELECT * FROM data_dictionary").toPandas()

# 3. Get Data (Your Logic)
dfData = spark.sql("SELECT * FROM gold_sales_summary").toPandas()

# 4. Create Report
vReport = EnterpriseExcelWriter("Monthly_Sales.xlsx", vConfig=vConfig)
vReport.fSetColumnMapping(dfDict)

# 5. Build Layout
vReport.fAddBanner("OFFICIAL SENSITIVE", "Warning")
vReport.fAddTitle("Monthly Performance")
vReport.fWriteDataframe(dfData, vAddTotals=True)

# 6. Save
vReport.fClose()
