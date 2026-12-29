=====
Egypt
=====

.. _egypt/installation:

Installation
============

:ref:`Install <general/install>` the following modules to get all the features of the Egyptian
localization:

.. list-table::
   :header-rows: 1

   * - Name
     - Technical name
     - Description
   * - :guilabel:`Egypt - Accounting`
     - `l10n_eg`
     - Default :ref:`fiscal localization package <fiscal_localizations/packages>`
   * - :guilabel:`Egyptian E-invoice Integration`
     - `l10n_eg_edi_eta`
     - :ref:`Egyptian Tax Authority (ETA) e-invoicing integration <egypt/e-invoicing>`

Additionally, the following modules are available but must be manually :ref:`installed
<general/install>`.

.. list-table::
   :header-rows: 1

   * - Name
     - Technical name
     - Description
   * - :guilabel:`Egypt E-Invoicing`
     - `l10n_eg_edi_eta`
     - Integration with the ETA portal to send and sign invoices to the tax authorities.
   * - :guilabel:`Egypt E-Receipts (POS)`
     - `l10n_eg_edi_pos`
     - Submission of POS sales receipts to the ETA and printing of ETA-compliant receipts.
   * - :guilabel:`Egypt - Internet of Things`
     - `l10n_eg_iot`
     - Integration module of hardware devices with Odoo.

.. _egypt/e-invoicing:

Egyptian e-invoicing
====================

.. note::
   The :guilabel:`Egypt - E-Invoicing` (`l10n_eg_edi_eta`) must be installed for e-invoicing with
   Odoo.

.. seealso::
   - `Video: Egypt E-invoicing <https://www.youtube.com/watch?v=NXuBPLR4pVw>`_
   - :doc:`/administration/upgrade`

.. _egypt/e-invoicing-eta-portal:

ETA registration
----------------

To obtain the API credentials for the integration with Odoo, first register your database on the ETA
portal:

#. Log into the `ETA portal <https://invoicing.eta.gov.eg>`_ for production databases.

   .. tip::
      Log into the `pre-production portal <profile.preprod.eta.gov.eg>`_ for testing purposes.

#. Select :guilabel:`View Taxpayer Profile` in the user menu.
#. In the :guilabel:`Reprensentatives` section, click :guilabel:`Register ERP`.
#. In the :guilabel:`Add ERP System` form, enter `Odoo`, select a :guilabel:`Client Secret`
   expiration, and click :guilabel:`Register`.
#. Copy and *store* the :guilabel:`Client ID`, :guilabel:`Client Secret 1`, and :guilabel:`Client
   Secret 2`. The portal **does not display them again** once the window is closed.

.. note::
   - Credentials for both production and pre-production portals are obtained through the ETA and
     must be requested for access.
   - If the secrets were not saved, click the three dots next to the ERP entry under
     :guilabel:`Representatives`, select :guilabel:`Regenerate Secrets`, and update the credentials
     in Odoo.

Configuration
-------------

To connect the Odoo database to the ETA portal, go to :menuselection:`Accounting --> Configuration
--> Settings` and scroll to the :guilabel:`Egypt E-Invoicing (ETA)` section. Then, select an
:guilabel:`API mode`:

- :guilabel:`Demo`:
- :guilabel:`Pre-production (Testing)`: connects using the pre-production environment credentials
  (:guilabel:`Client ID` and :guilabel:`Secret Key`) :ref:`obtained from the ETA
  <egypt/e-invoicing-eta-portal>`.
- :guilabel:`Production (Live)`: connects using the production environment credentials
  (:guilabel:`Client ID` and :guilabel:`Secret Key`) :ref:`obtained from the ETA
  <egypt/e-invoicing-eta-portal>`.






Click :guilabel:`Save` when done.

You must register your Odoo ERP system on your ETA portal to get your API credentials. You need
these codes to :ref:`configure your Odoo Accounting app <egypt/e-invoicing-configuration>`.

Access your company profile on the ETA portal by clicking on :guilabel:`View Taxpayer Profile`.

.. image:: egypt/taxpayer-profile.png
   :align: center
   :alt: Clicking on "View Taxpayer Profile" on an ETA invoicing portal

Next, go to the :guilabel:`Representatives` section and then click on :guilabel:`Register ERP`.
Fill out the :guilabel:`ERP Name` (e.g., `Odoo`) and leave the other fields empty.

.. image:: egypt/add-erp-system.png
   :align: center
   :alt: Filling out of the form to register an ERP system on the ETA portal.

Once successfully registered, the website displays your API credentials:

- Client ID
- Client Secret 1
- Client Secret 2

.. note::
   - ETA should give you a username and a password to access their online portal.
   - Ask ETA to provide you with preproduction portal access as well.
   - These codes are confidential and should be stored safely.

.. _egypt/e-invoicing-configuration:

Configuration on Odoo
---------------------

To connect your Odoo database to your ETA portal account, go to :menuselection:`Accounting -->
Configuration --> Settings --> ETA E-Invoicing Settings`, and set the :guilabel:`ETA Client ID` and
:guilabel:`ETA Secret` that you retrieved when you :ref:`registered Odoo on your ETA portal
<egypt/e-invoicing-eta-portal>`. Set an invoicing threshold if needed.

.. image:: egypt/eta-api-integration.png
   :align: center
   :alt: Configuration of the ETA E-Invoicing credentials in Odoo Accounting

.. important::
   - **Test on your preproduction portal** before starting to issue real invoices on the production
     ETA portal.
   - **Credentials** for preproduction and production environments are different. Make sure to
     update them on Odoo when you move from one environment to another.
   - If not done yet, fill out your company details with your company's full address, country, and
     Tax ID.

.. _egypt/e-invoicing-eta-codes:

ETA codes
~~~~~~~~~

E-invoicing works with a set of codes provided by the ETA. You can use the `ETA documentation
<https://sdk.preprod.invoicing.eta.gov.eg/codes/>`_ to code your business attributes.

Most of these codes are handled automatically by Odoo, provided that your :ref:`branches
<egypt/e-invoicing-branches>`, :ref:`customers <egypt/e-invoicing-customers>`, and :ref:`products
<egypt/e-invoicing-products>` are correctly configured.

- Company Information:

  - Company Tax ID
  - | Branch ID
    | If you have only one branch, use ``0`` as the branch code.
  - Activity type Code

- Other Information:

  - | Product Codes
    | Your company's products should be coded and matched with their **GS1** or **EGS** codes.
  - | Tax Codes
    | Most of the taxes codes are already configured on Odoo in the :guilabel:`ETA Code (Egypt)`
      field. We advise you to make sure these codes match your company's taxes.

.. seealso::
   - `Egyptian eInvoicing & eReceipt SDK - Code Tables
     <https://sdk.preprod.invoicing.eta.gov.eg/codes/>`_
   - :doc:`../accounting/taxes`

.. _egypt/e-invoicing-branches:

Branches
~~~~~~~~

Create a contact and a journal for each branch of your company and configure its ETA settings.

To do so, go to :menuselection:`Accounting --> Configuration --> Journals`, then click on
:guilabel:`Create`.

Name the journal according to your company's branch and set the :guilabel:`Type` as
:guilabel:`Sales`. Next, open the :menuselection:`Advanced Settings` tab and fill out the
:guilabel:`Egyptian ETA settings` section:

- In the :guilabel:`Branch` field, select the branch's contact or create it.
- Set the :guilabel:`ETA Activity Code`.
- Set the :guilabel:`ETA Branch ID` (use ``0`` if you have one branch only).

.. image:: egypt/branch-journal.png
   :align: center
   :alt: Sales journal configuration of an Egyptian company's branch

.. important::
   The contact selected in the :guilabel:`Branch` field must be set as a :guilabel:`Company`
   (**not** as an :guilabel:`Individual`), and the :guilabel:`Address` and :guilabel:`Tax ID` fields
   must be filled out.

.. _egypt/e-invoicing-customers:

Customers
~~~~~~~~~

Make sure your customers' contact forms are correctly filled out so your e-invoices are valid:

- contact type: :guilabel:`Individual`: or :guilabel:`Company`:
- :guilabel:`Country`:
- :guilabel:`Tax ID`: Tax ID or Company registry for companies. National ID for individuals.

.. note::
   You can edit your customers' contact forms by going to :menuselection:`Accounting --> Customers
   --> Customers`.

.. _egypt/e-invoicing-products:

Products
~~~~~~~~

Make sure your products are correctly configured so your e-invoices are valid:

- :guilabel:`Product Type`: storable products, consumables, or services.
- :guilabel:`Unit of Measure`: if you also use Odoo Inventory and have enabled :doc:`Units of
  Measure <../../inventory_and_mrp/inventory/product_management/configure/uom>`.
- :guilabel:`Barcode`: **GS1** or **EGS** barcode
- :guilabel:`ETA Item code` (under the :menuselection:`Accounting` tab): if the barcode doesn't
  match your ETA item code.

.. note::
   You can edit your products by going to :menuselection:`Accounting --> Customers --> Products`.

.. _egypt/e-invoicing-usb-authentication:

USB authentication
------------------

Each person who needs to electronically sign invoices needs a specific USB key to authenticate and
send invoices to the ETA portal through an ERP.

.. note::
   You can contact the :abbr:`ETA (Egyptian Tax Authority)` or `Egypt Trust
   <https://www.egypttrust.com/>`_ to get these USB keys.

.. _egypt/e-invoicing-virtual-iot:

Install Odoo's Windows virtual IoT
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The :doc:`Windows virtual IoT <../../general/iot/windows_iot>` acts as a bridge between your
computer and your Odoo database hosted online.

Follow the :doc:`installation instructions for the Windows virtual IoT
<../../general/iot/windows_iot>`. Once installed:

.. important::
   Make sure to follow all the steps of the Windows virtual IoT installation, including connecting
   the Windows virtual IoT to your Odoo database.

#. Open the :ref:`virtual IoT homepage <iot/windows_iot/homepage>`
#. Click the :icon:`manufacturing` (:guilabel:`cogs`) button then :guilabel:`Credentials`.
#. Copy the content under the :guilabel:`Proxy Access Token (for Egypt only)` field and save it for
   the next step.

.. _egypt/e-invoicing-usb-configuration:

Configure the USB key
~~~~~~~~~~~~~~~~~~~~~

Once the Windows virtual IoT is installed, configure your USB key by going to
:menuselection:`Accounting --> Configuration --> Thumb Drive` and clicking :guilabel:`New`:

#. Select the :guilabel:`Company`.
#. Enter the :guilabel:`ETA USB Pin` given to you by your USB key provider.
#. Paste the :guilabel:`Access Token` :ref:`provided on the virtual IoT homepage
   <egypt/e-invoicing-virtual-iot>`.
#. Click :guilabel:`Get certificate`.

.. image:: egypt/thumb-drive.png
   :alt: Creating a new thumb drive for the e-invoicing of an egyptian company.
