   
   	@RequestMapping(value = "/search", method = { RequestMethod.POST }, produces = MediaType.APPLICATION_JSON)
    @ApiOperation(value = "Search customer method", notes = "this method returns filtered customers", response = ResponseEntity.class)
    @MAFValidator(validator = CustomerControllerValidator.SearchCustomerValidator.class)
    public ResponseEntity<BaseResponse<Page<SearchCustomerResponse>>> searchCustomer(@RequestBody SearchCustomerRequest request, Pageable pageable) throws SystemException, MafSystemException, BusinessException {
        SearchCustomerFilterDto searchCustomerFilterDto = dozerMapper.map(request, SearchCustomerFilterDto.class);
        SearchCustomerListResponseDto filteredCustomerList = searchCustomerV2Service.searchAllCustomers(searchCustomerFilterDto);

        //Mapping
        List<SearchCustomerResponse> response = filteredCustomerList.getCustomerList().stream().map(x -> dozerMapper.map(x, SearchCustomerResponse.class)).collect(Collectors.toList());

        return MafResponseEntity.ok(new BaseResponse<>(new PageImpl<>(response, pageable, filteredCustomerList.getCustomerListOriginalSize())));
    }
   
    private String profilePic = StringUtils.EMPTY; //Profil fotoğrafı

   if (!SelfServiceConstants.CALLCENTER_APPLICATION.equals(clientRequestInfo.getApplicationId())) {
            customerList.forEach(customer -> {
                Optional<String> picture = customerV2Service.findProfilePicture(customer.getIdentityNo());
                picture.ifPresent(customer::setProfilePic);
            });
        }
		
		
		----------------------------------------
		
		Optional.ofNullable(identityNumber).orElseThrow(() ->{
			if(activityTypesEnum!=null) sessionActivityLogService.failActivityOperation(activityTypesEnum.getValue());
			return new BusinessException("", "TCKN boş olamaz");
		});
		
			Message message = Optional.ofNullable(messageService.findByCode(MessageConstants.CUSTOMER_CONTACT_INFO_MESSAGE))
				.orElseThrow(() ->{
					if(activityTypesEnum!=null) sessionActivityLogService.failActivityOperation(activityTypesEnum.getValue());
					return new BusinessException("", ERROR_FETCHING_DATA);
				} );
				
				
				@Transactional(propagation = Propagation.REQUIRES_NEW)
				
-------------------------------------------------------------



		//Fetch questions based on the parameters
		List<SecurityQuestions> securityQuestions = Optional.ofNullable(secQuestionsRepository.findAllByStatusAndCallTypeAndAuthType(1,
				request.getCallType(), request.getAuthenticationId())).
				orElseThrow(() -> {
					logger.error("Soru listesi getirilirken beklenmeyen bir hata oluştu");
					return new BusinessException(errorMessage);
				});

---------------------------------------------------------


  Optional.ofNullable(city).orElseThrow(() -> new MafSystemException("Şehir kodu bulunamadı"));


-------------------------

	@GetMapping(value = "/lifePolicyDocument", produces = MediaType.APPLICATION_JSON)
	@ApiOperation(value = "lifePolicyDocument", notes = "Returns life policy pdf file", response = LifePolicyDocumentResponse.class)
	@MAFValidator(validator = SelfDocumentControllerValidator.LifePolicyDocumentValidator.class)
	public BaseResponse<LifePolicyDocumentResponse> getLifePolicyDocument(@ModelAttribute LifePolicyDocumentRequest request) throws Exception {
		LifePolicyDocumentRequestDto requestDto = dozerMapper.map(request, LifePolicyDocumentRequestDto.class);
		LifePolicyDocumentResponseDto lifePolicyDocumentResponseDto = selfDocumentService.getLifePolicyDocument(requestDto);
		return new BaseResponse<>(dozerMapper.map(lifePolicyDocumentResponseDto, LifePolicyDocumentResponse.class));



