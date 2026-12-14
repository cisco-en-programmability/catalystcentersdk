.. _User API Doc:

.. currentmodule:: catalystcentersdk

============
User API Doc
============


-----------------
CatalystCenterAPI
-----------------

The :class:`CatalystCenterAPI` class creates "connection objects" for working with the Catalyst Center APIs and hierarchically organizes the Catalyst Center APIs and their endpoints underneath these connection objects.


CatalystCenterAPI versions
==========================

Each supported version has its own page, with one page per API group and a
summary of all its methods.

.. toctree::
    :maxdepth: 1

    v3_2_3_0
    v3_1_6_0
    v3_1_3_0
    v2_3_7_9
    v2_3_7_6_1


CatalystCenterAPI Class
=======================

.. autoclass:: CatalystCenterAPI()
    :members:

    .. automethod:: CatalystCenterAPI.__init__



.. _authentication:

authentication
--------------

.. autoclass:: catalystcentersdk.api.authentication.Authentication()



.. _custom_caller:

custom_caller
-------------

.. autoclass:: catalystcentersdk.api.custom_caller.CustomCaller()


.. _Catalyst Center Data Object:

Catalyst Center Data Object
===========================


.. _MyDict:

MyDict
------

.. autoclass:: catalystcentersdk.models.mydict.MyDict()
    :members:
    :exclude-members: get_dict, clear, fromkeys, pop, popitem, setdefault, update, values


.. _DownloadResponse:

DownloadResponse
----------------

.. autoclass:: catalystcentersdk.restsession.DownloadResponse()
    :members:


.. _Exceptions:

Exceptions
==========

.. autoexception:: catalystcentersdkException()
    :show-inheritance:
    :members:

.. autoexception:: AccessTokenError()
    :show-inheritance:
    :members:

.. autoexception:: VersionError()
    :show-inheritance:
    :members:

.. autoexception:: ApiError()
    :show-inheritance:
    :members:

.. autoexception:: RateLimitError()
    :show-inheritance:
    :members:

.. autoexception:: RateLimitWarning()
    :show-inheritance:
    :members:

.. autoexception:: MalformedRequest()
    :show-inheritance:
    :members:

.. autoexception:: DownloadFailure()
    :show-inheritance:
    :members:



*Copyright (c) 2026 Cisco Systems.*
